
I bought an AMD Ryzen AI Max 395 minicomputer with 128GB last October to deploy, run and fine-tune smaller LLMs.

<img width=20% height=20% alt="minicomputer" src="https://github.com/user-attachments/assets/40540d51-b848-47aa-b915-c4cca02e5fba" />


I installed Fedora 44 (rawhide) because I wanted to pull in the latest kernel, 6.18 at that time, to fix a nasty bug causing the GPU to hang - see [details](https://github.com/ROCm/ROCm/issues/5151). I configured it to use only 4 GB of its 128 GB of memory as exclusive VRAM, leaving 124 GB of unified memory for LLM stuff.


### Inference

Basically there are two alternatives for plain inference:


<img src="https://user-images.githubusercontent.com/1991296/230134379-7181e485-c521-4d23-a0d6-f7b3b61ba524.png" height=5% width=5% />

llama.cpp is the premium choice for quantized models: for many LLMs you can choose between different quantization levels and strike a very detailed balance between memory footprint and token prediction accuracy.
So if you want to run a large model like gpt-oss-120 with decent KV cache on 124GB, llama.cpp is your choice.

To build llama.cpp for AMD GPUs and iGPUs there are two alternatives, [Vulkan](https://vulkan.org/) and [ROCm](https://github.com/ROCm/ROCm). I had some issues with the Vulkan based llama.cpp installation that comes with LMStudio such as garbled output and the ROCM based instance simply doesn't support my hardware, so I had to turn elsewhere. I ended up with (lemonade.ai)[https://github.com/lemonade-sdk], specifically with the llama.cpp on ROCm build that is part of it. AMD started spending development efforts to improve lemonade, so I'm expecting decent quality for the foreseeable future. 

[ollama](https://ollama.com/) unfortunately made a choice to integrate and modify llama.cpp instead of running it as a subprocess. As a result it typically takes a while until new models or new hardware is supported - it took 3 additional months to get granite-4 support in ollama after llama.cpp support was available and ollama still doesn't support Strix Halo beyond experimental Vulkan support.
If I need a proper Ollama REST API for LLMs I resort to [llama-swappo](https://github.com/kooshi/llama-swappo/), a thin Go based proxy server that starts llama.cpp as subprocess. For a similar OpenAI compatible proxy I use [llama-swap](https://github.com/mostlygeek/llama-swap).

<br>



<img src="https://docs.vllm.ai/en/latest/assets/logos/vllm-logo-text-light.png" height=6% width=6% />

[vLLM](https://docs.vllm.ai/en/latest/) is much more tricky to install: it is closer to depends on pytorch, transformers library, triton language for specific kernels, hardware support for quantization etc. To avoid any dependency woes I looked for a vLLM container and found the [vLLM toolbox](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes), specifically built for my hardware. I build the docker container with the latest ROCm libraries, upgraded the transformers library in the running container and have been able to run various models natively

vLLM operates closer to the hardware, so support for quantization or certain matrix operations is limited:
- lack of native FP8 support*. As a result I cannot run devstral-small-2 which has only been published as FP8 quantized model.
- torch._scaled_mm(), fast matrix multiplication for quantized data, is not supported - [here](https://gist.github.com/drisspg/783616821043ab4594b9784f556c6714). This hit me when running some AWQ-4bit quantized models.
- Lack of support for quantized kernels such Marlin, Conch etc.

FP16 is well supported, smaller quantizations are not. While [vLLM quantization support](https://docs.vllm.ai/en/latest/features/quantization/#supported-hardware) shows AMD GPU support for FP8 this is only valid for the Instinct series.

It also took some efforts to [deploy Granite-4](https://github.com/sedgewickmm18/notebooks-attic/wiki/Deploying-Granite%E2%80%904.0-family-to-a-Strix-Halo-minicomputer) due to its mamba-2 blocks.

#### Others

There is no support for SGLang yet and I haven't come across any docker image yet. The [ticket](https://github.com/sgl-project/sglang/issues/5131) for Strix Halo support has been automatically closed due to inactivity, so apparently that's not on their roadmap.


### Some results

In contrast to the very detailed performance results [here](https://kyuz0.github.io/amd-strix-halo-vllm-toolboxes/) I can only report crude impressions for this simple MCP use case built on Langflow

<img width=50% height=50% alt="MCP use case" src="https://github.com/user-attachments/assets/6b235765-3728-4c39-a707-3c13285c62ce" />


I started llama.cpp with
`ROCBLAS_USE_HIPBLASLT=1 LD_LIBRARY_PATH=/home/markus/src/llama-lemonade build/llama-swap-linux-amd64 -listen 0.0.0.0:8080`
activated `GLM-4.7-Flash-UD-Q8_K_XL.gguf` and let it process the ~16000 tokens initial context with all the tool descriptions
for the data intelligence MCP server.

Then I started the vllm docker container `localhost/vllm:latest` I've prepared before with

```
docker run --rm -it --privileged --device=/dev/kfd --device=/dev/dri --network=host --group-add video --group-add render -v /home/markus/.cache/huggingface:/root/.cache/huggingface --name vllm  localhost/vllm:latest bash
```
and fired up vllm to server GLM-4.7-Flash unquantized with
`vllm serve zai-org/GLM-4.7-Flash --port 8080 --gpu-memory-utilization 0.9 --enable-auto-tool-choice --tool-call-parser glm47`

It took ~40sec to process the initial context on llama.cpp vs. ~14 secs on vLLM. This by no means a rigorous experiment but my overall observation is that vLLM beats llama.cpp for unquantized models. I also admit that I wasn't playing fair here because I'm likely comparing quantization effects rather than software. 

Nevertheless, my goal was not a fair comparison but to find a combination of LLM and LLM server that delivers the biggest bang for the buck on my hardware in terms of accuracy and performance. 
