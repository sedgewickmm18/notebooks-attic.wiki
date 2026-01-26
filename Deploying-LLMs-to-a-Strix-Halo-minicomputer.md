
I bought an AMD Ryzen AI Max 395 minicomputer with 128GB last October to deploy, run and fine-tune smaller LLMs.

I installed Fedora 44 (rawhide) because I wanted to pull in the latest kernel, 6.18 at that time, to fix a nasty bug causing the GPU to hang - see [details](https://github.com/ROCm/ROCm/issues/5151). I configured it to use only 4 GB of its 128 GB of memory as exclusive VRAM, leaving 124 GB of unified memory for LLM stuff.


### Inference

Basically there are two alternatives for plain inference:


<img src="https://user-images.githubusercontent.com/1991296/230134379-7181e485-c521-4d23-a0d6-f7b3b61ba524.png" height=5% width=5% />

llama.cpp is the premium choice for quantized models: for many LLMs you can choose between different quantization levels and strike a very detailed balance between memory footprint and token prediction accuracy.
So if you want to run a large model like gpt-oss-120 with decent KV cache on 124GB, llama.cpp is your choice.

To build llama.cpp for AMD GPUs and iGPUs there are two alternatives, [Vulkan](https://vulkan.org/) and [ROCm](https://github.com/ROCm/ROCm). I had some issues with the Vulkan based llama.cpp installation that comes with LMStudio such as garbled output and the ROCM based one doesn't support my hardware, so I had to turn elsewhere. I ended up with (lemonade.ai)[https://github.com/lemonade-sdk], specifically with the llama.cpp on ROCm build that is part of it. 

[ollama](https://ollama.com/) doesn't support Strix Halo (beyond experimental Vulkan support). I'm using [llama-swappo](https://github.com/kooshi/llama-swappo/) to provide an Ollama REST API and [llama-swap](https://github.com/mostlygeek/llama-swap) for an OpenAI compatible API.

<br>



<img src="https://docs.vllm.ai/en/latest/assets/logos/vllm-logo-text-light.png" height=6% width=6% />

[vLLM](https://docs.vllm.ai/en/latest/) is much more tricky to install: it is closer to depends on pytorch, transformers library, triton language for specific kernels, hardware support for quantization etc. To avoid any dependency woes I looked for a vLLM container and found the [vLLM toolbox](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes), specifically built for my hardware. I build the docker container with the latest ROCm libraries, upgraded the transformers library in the running container and have been able to run various models natively

vLLM operates closer to the hardware, so support for quantization or certain matrix operations is limited:
- lack of FP8 support - see (vLLM FP8)[https://docs.vllm.ai/en/v0.5.0.post1/quantization/fp8.html]. As a result I cannot run devstral-small-2
- torch._scaled_mm(), fast matrix multiplication for quantized data, is not supported - [here](https://gist.github.com/drisspg/783616821043ab4594b9784f556c6714). This hit me when running some AWQ-4bit quantized models.

It also took some efforts to [deploy Granite-4](https://github.com/sedgewickmm18/notebooks-attic/wiki/Deploying-Granite%E2%80%904.0-family-to-a-Strix-Halo-minicomputer) due to the mamba-2 blocks.

#### Others

There is no support for SGLang yet and I haven't come across any docker image yet. The [ticket](https://github.com/sgl-project/sglang/issues/5131) for Strix Halo support has been automatically closed due to inactivity, so apparently that's not on their roadmap.


### Some results

In contrast to the very detailed performance results [here](https://kyuz0.github.io/amd-strix-halo-vllm-toolboxes/) I can only report crude impressions:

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

It took ~40sec to process the initial context on llama.cpp vs. ~14 secs on vLLM.
