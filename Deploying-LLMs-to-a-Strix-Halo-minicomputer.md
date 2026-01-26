
I bought an AMD Ryzen AI Max 395 minicomputer with 128GB last October to deploy, run and fine-tune smaller LLMs.

I installed Fedora 44 (rawhide) because I wanted to pull in the latest kernel, 6.18 at that time, to fix a nasty bug causing the GPU to hang - see [details](https://github.com/ROCm/ROCm/issues/5151). I configured it to use only 4 GB of its 128 GB of memory as exclusive VRAM, leaving 124 GB of unified memory for LLM stuff.

