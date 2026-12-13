# Getting Started

## What this does, in plain English

**ROCm** is AMD's equivalent of NVIDIA's CUDA. It's what lets AI tools like PyTorch use your graphics card for the heavy maths instead of your CPU. On Windows, AMD's official PyTorch builds only support newer cards (RX 7000 and RX 9000). RDNA2 cards (RX 6000) are left out.

But AMD publishes **nightly builds**: automatic daily builds from its open-source build system, [TheRock](https://github.com/ROCm/TheRock). Those nightlies include RDNA2, and they turn out to work on Windows. This project documents how to use them, tests what works, and measures how fast it is.

## The three parts

You don't need all of them. Pick what matches what you want to run.

| Part | What it gives you | Who needs it |
|---|---|---|
| **1. PyTorch** | A Python environment where PyTorch uses your GPU | Anyone running Python AI tools (Whisper, text-to-speech, your own scripts) |
| **2. System-wide runtime** | Copies the ROCm runtime to `C:\ROCm\7.12` and adds it to your PATH | Anyone running **native Windows apps** that use ROCm, like llama.cpp |
| **3. llama.cpp** | The official llama.cpp ROCm build, working on your card | Anyone running local LLMs with llama.cpp |

Part 2 needs Part 1 first, because it copies the runtime out of the Python packages that Part 1 downloads. Part 3 needs Part 2.

## What you need

- Windows 11 and an RDNA2 Radeon card. See [Supported Cards](Supported-Cards).
- A recent AMD graphics driver (Adrenalin 26.1.1 or newer; 26.9.1 was tested).
- Several GB of free disk space. The ROCm download alone is about 2.2 GB, plus PyTorch. Part 2 copies another 2.6 GB.
- **Not** the AMD HIP SDK. It was never installed on the test machine.
- **Not** `HSA_OVERRIDE_GFX_VERSION`. That old Linux trick isn't needed here.

## Next step

Follow [SETUP.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/SETUP.md) step by step. If something goes wrong, check [Troubleshooting](Troubleshooting).

## Undoing it

- Part 2: run `scripts\uninstall-system-runtime.ps1`. It restores your old PATH from the backup it made.
- Part 1: delete the `RCOm-windows-gfx1030` folder. Nothing else was installed system-wide except `uv`.
