# FAQ

**Is this official?**
No. AMD's official Windows PyTorch builds only cover RX 7000 and RX 9000, and its HIP SDK support tables for 7.1.1 and 7.2.0 mark RDNA2 unsupported (one AMD page for 7.2.1 says otherwise). This uses AMD's own nightly builds, which happen to include RDNA2 and happen to work.

**Is it safe?**
It doesn't modify drivers or system files. Part 1 is a self-contained Python environment in one folder. Part 2 copies files to `C:\ROCm\7.12` and changes your **user** PATH, after backing it up, and the uninstall script undoes it.

**Can AMD break it?**
Yes. Nightly builds can change or be removed, and the download URL is a `v2-staging` address. The repo records the exact versions that were tested (`2.10.0+rocm7.12.0a20260204`) so a working setup can be rebuilt if newer nightlies break. Those exact builds could still be installed fresh on 2026-12-11.

**Do I need the HIP SDK?**
No. It wasn't installed on the test machine, and everything worked.

**Do I need `HSA_OVERRIDE_GFX_VERSION`?**
No. That's a Linux workaround that isn't needed here.

**Why not WSL?**
WSL works on some setups, but it adds a Linux VM, a separate file system and extra GPU passthrough layers. This runs natively, so Windows apps like llama.cpp can use ROCm directly.

**Why not ZLUDA?**
ZLUDA translates CUDA calls for AMD cards. The ZLUDA-based project we looked at only validates an RX 9060 XT and targets C++ LibTorch, not Python PyTorch. This project uses AMD's own ROCm stack instead.

**Does training work?**
Not tested yet. Only inference was tested. Training and backward passes, `torch.compile`, Triton kernels, image generation and multi-GPU are all untested. bf16 worked for inference in one model (Qwen3-TTS). Reports are welcome.

**Does text-to-speech work?**
Yes. Chatterbox Turbo ran at about 2.7x faster than real time in fp32, after turning MIOpen off. See [Voice and Audio](Voice-and-Audio).

**Which llama.cpp release should I use?**
Any recent release with a Windows ROCm zip should work with the same setup. The benchmarks used b12921, and b13132 was also tested. New model families can need a newer release.

**Will it work on my card?**
Only the RX 6800 XT is confirmed. See [Supported Cards](Supported-Cards), and please [report your result](Reporting-Your-Card).

**Does this repo include AMD, PyTorch or llama.cpp files?**
No. The scripts download or copy from official sources, and those projects keep their own licenses. This repo is MIT.

**Who figured this out?**
[ssubedir/RCOm-windows-gfx1030](https://github.com/ssubedir/RCOm-windows-gfx1030) found that the gfx103X nightlies run on Windows and wrapped the PyTorch setup. This project adds the system-wide runtime, the llama.cpp setup, benchmarks and documentation. AMD's [TheRock](https://github.com/ROCm/TheRock) builds the nightlies.
