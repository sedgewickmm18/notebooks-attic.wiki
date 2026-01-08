
### Deploying Granite-4.0 family to a Strix Halo minicomputer

#### Intro

The Granite-4.0 architecture is based on Mamba-2 blocks with some occasional Transformers blocks in between. For more background on Mamba please see Sascha Kirch's series [here](https://sascha-kirch.github.io/blog.html). Although he never got around covering Mamba-2, his blog articles are well written, cover mathematical basics as well as computational efficiency and last but not least his visuals are real eye pleasers.

While inference on Granite-4.0 is significantly faster than its predecessors due to its Mamba-2 based architecture, deployment with vLLM takes more effort.

#### Preparing the environment

My minicomputer is running on Fedora 44 (rawhide), because kernel 6.18 fixes a nasty bug causing the GPU to hang. I'm only using 8 GB of its 128 GB of memory as exclusive VRAM, so I have 120 GB of unified memory left for running models.

I configured the linux kernel parameters as follows
```
BOOT_IMAGE=(hd0,gpt5)/vmlinuz-6.18.0-65.fc44.x86_64 root=UUID=26b0fd99-8db8-4db8-9fc6-95f6fa4e4bd0 ro rootflags=subvol=root rhgb quiet amd_iommu=off amdgpu.cwsr_enable=0 amdgpu.gttsize=131072 ttm.pages_limit=33554432 amdttm.page_pool_size=33554432
```


For the dirty hands-on works I departed from AMD's blog article [Run granite-4-0 models with AMD Instinct GPUs](https://www.amd.com/en/developer/resources/technical-articles/2025/run-granite-4-0-models-with-amd-instinct-gpus.html). So I pulled the specific docker image, did a few minor modifications, set a few environment variables - mostly `HSA_OVERRIDE_GFX_VERSION=11.0.0`, gave it a go and watched it reacting to the prompts.

Modifications:

* export HSA_OVERRIDE_GFX_VERSION=11.0.0
* modify the LLM constructor to take the additional argument 

#### 

