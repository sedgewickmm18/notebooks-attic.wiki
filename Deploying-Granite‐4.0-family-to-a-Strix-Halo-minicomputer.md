
### Deploying Granite-4.0 family to a Strix Halo minicomputer

#### Intro

The Granite-4.0 architecture is based on Mamba-2 blocks with some occasional Transformers blocks in between. For more background on Mamba please see Sascha Kirch's series [here](https://sascha-kirch.github.io/blog.html). Although he never got around covering Mamba-2, his blog articles are well written, cover mathematical basics as well as computational efficiency and last but not least his visuals are real eye pleasers.

While inference on Granite-4.0 is significantly faster than its predecessors due to its Mamba-2 based architecture, deployment with vLLM takes more effort.

#### Preparing the environment

My minicomputer is running on Fedora 44 (rawhide), because kernel 6.18 fixes a nasty bug causing the GPU to hang. I'm only using 4 GB of its 128 GB of memory as exclusive VRAM, so I have 124 GB of unified memory left for running models.


I configured the linux kernel parameters as follows
```
BOOT_IMAGE=(hd0,gpt5)/vmlinuz-6.18.0-65.fc44.x86_64 root=UUID=26b0fd99-8db8-4db8-9fc6-95f6fa4e4bd0 ro rootflags=subvol=root rhgb quiet amd_iommu=off amdgpu.cwsr_enable=0 amdgpu.gttsize=126976 ttm.pages_limit=32505856 amdttm.page_pool_size=32505856
```
See [here](https://github.com/ROCm/ROCm/issues/5724) for more background
and also [here](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes) for the settings

Initially I had gttsize set to 131072 (all of 128 GB) which caused larger models with larger KV cache to eat into my exclusive VRAM causing the screen to simply go dark.


For the dirty hands-on works I departed from AMD's blog article [Run granite-4-0 models with AMD Instinct GPUs](https://www.amd.com/en/developer/resources/technical-articles/2025/run-granite-4-0-models-with-amd-instinct-gpus.html). So I pulled the specific docker image, rocm/vllm-dev:granite_4_preview, and slightly modified the setup after starting the container.

Modifications:

* Accept RDNA 3.5 graphics architecture

   export HSA_OVERRIDE_GFX_VERSION=11.0.0
* Modify the LLM constructor to limit the amount of gpu memory used to account for exclusive VRAM.

  `llm = LLM(model="ibm-granite/granite-4.0-micro", gpu_memory_utilization=0.8)`


#### Bringing the results over to a 'standard' vLLM container

Donato Capitella aka kyuz0 provides vLLM docker containers with the latest-and-greatest ROCM libraries for RDNA 3.5 based GPU architectures. I prefer his docker image because he publishes Dockerfile and benchmark results on [github](https://kyuz0.github.io/amd-strix-halo-vllm-toolboxes/)

I'd also like to point out his non-hardware related video series about ML/AI topics [here](https://llm-chronicles.com/).


So I pulled `docker.io/kyuz0/vllm-therock-gfx1151:latest` and followed the recipe for Granite-3.3 first. Granite-3.3's architecture is pretty straight-forward so it's less demanding on torch's backend for GEMM. At least that's what I come to believe ..

That worked pretty well, so I proceeded to Granite 4.0 - and crashed my box with the . Not good.😪

When the machine came back I planned to mimic what the AMD IBM joint team had been doing and copied over the pytorch TunableOps files on the granite-4.0 specific docker container along with the environment variable settings. You'll find these settings along with the files in the `data/afo_granite4` subdirectory - no need to pull the entire image and copy stuff between two docker containers.

Note that the tuning has been run on a different architecture (gfx942 instead of gfx1151) with different ROCM library versions (7.0.0 instead of 7.11), but fortunately this is ignored.

Now I started the container again

```
docker run --rm -it --privileged --device=/dev/kfd --device=/dev/dri --network=host --group-add video --group-add render -v /home/markus/.cache/huggingface:/root/.cache/huggingface --name granite4 docker.io/kyuz0/vllm-therock-gfx1151 bash
```

sharing my model cache with the container as usual.

I copied over the tuning files, exported the environment variables, and started granite-4 with

```
vllm serve ibm-granite/granite-4.0-h-micro --gpu-memory-utilization 0.8 --port 8080 --enable-auto-tool-choice --tool-call-parser hermes
```

and voilà granite-4.0-h-micro is served. 😊

See [granite-4.0-h-micro](https://huggingface.co/ibm-granite/granite-4.0-h-micro) for more information (4 attention layers, 36 mamba-2 blocks)

With proper kernel setting - see above - I have been able to also serve the largest model of the family, ibm-granite/granite-4.0-h-small.

#### Final words

vLLM is way more sensitive to the underlying hardware and the system software stack than llama.cpp. There are limits to quantizations - I cannot run FP8, so I still need llama.cpp to run devstral-2, but ...

Compared to llama.cpp built for ROCM from [lemonade.ai](https://lemonade-server.ai/) running granite-4 on vLLM feels significantly faster, so it's worth the effort. Note: I have to numbers to back up this performance claim (yet).
