
I bought an AMD Ryzen AI Max 395 minicomputer with 128GB last October to deploy, run and fine-tune smaller LLMs.

I installed Fedora 44 (rawhide) because I wanted to pull in the latest kernel, 6.18 at that time, to fix a nasty bug causing the GPU to hang - see [details](https://github.com/ROCm/ROCm/issues/5151). I configured it to use only 4 GB of its 128 GB of memory as exclusive VRAM, leaving 124 GB of unified memory for LLM stuff.


### Inference

Basically there are two alternatives for plain inference:

* llama.cpp family
<img src="https://user-images.githubusercontent.com/1991296/230134379-7181e485-c521-4d23-a0d6-f7b3b61ba524.png" height=20% width=20% />

llama.cpp is the premium choice for quantized models: for many LLMs you can choose between different quantization levels and strike a very detailed balance between memory footprint and token prediction accuracy.
So if you want to run a large model (like gpt-oss-120) on 124GB, llama.cpp is your choice.

To build llama.cpp for AMD GPUs and iGPUs there are two alternatives, [Vulkan](https://vulkan.org/) and [ROCm](https://github.com/ROCm/ROCm). I had some issues with the Vulkan based llama.cpp installation that comes with LMStudio such as garbled output and the ROCM based one doesn't support my hardware, so I had to turn elsewhere. I ended up with (lemonade.ai)[https://github.com/lemonade-sdk], specifically with the llama.cpp on ROCm build that is part of it. 

[ollama](https://ollama.com/) doesn't support Strix Halo (beyond experimental Vulkan support)

<br>

* vLLM

<img src="https://docs.vllm.ai/en/latest/assets/logos/vllm-logo-text-light.png" height=20% width=20% />


[vLLM](https://docs.vllm.ai/en/latest/) is much more tricky to install: it is closer to depends on pytorch, transformers library, triton language for specific kernels, hardware support for quantization etc. To avoid any dependency woes I looked for a vLLM container and found the [vLLM toolbox](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes), specifically built for my hardware. I build the docker container with the latest ROCm libraries, upgraded the transformers library in the running container and have been able to run various models natively

vLLM operates closer to the hardware, so support for quantization or certain matrix operations is limited:
- lack of FP8 support - see (vLLM FP8)[https://docs.vllm.ai/en/v0.5.0.post1/quantization/fp8.html]. As a result I cannot run devstral-small-2
- torch._scaled_mm(), fast matrix multiplication for quantized data, is not supported - [here](https://gist.github.com/drisspg/783616821043ab4594b9784f556c6714). This hit me when running some AWQ-4bit quantized models.

It also took some efforts to [deploy Granite-4](https://github.com/sedgewickmm18/notebooks-attic/wiki/Deploying-Granite%E2%80%904.0-family-to-a-Strix-Halo-minicomputer) due to the mamba-2 blocks.


There is no support for SGLang yet and I haven't come across any docker image yet. The [ticket](https://github.com/sgl-project/sglang/issues/5131) for Strix Halo support has been automatically closed due to inactivity, so apparently that's not on their roadmap.


