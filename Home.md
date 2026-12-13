# rocm-windows-rdna2 wiki

Run **PyTorch** and **llama.cpp** on AMD **RDNA2** Radeon cards (RX 6000 series) on **native Windows** with AMD's ROCm. No WSL, no ZLUDA, and no HIP SDK install.

> **Status: confirmed on one card, unofficial.** Everything was tested on an **RX 6800 XT (gfx1030) on Windows 11**. AMD's official Windows PyTorch builds don't support RDNA2. This works because AMD's nightly builds include RDNA2, and those builds can change or disappear.

## Start here

| If you want to... | Read |
|---|---|
| Understand what this is and what you need | [Getting Started](Getting-Started) |
| Check whether your card should work | [Supported Cards](Supported-Cards) |
| Decide between the ROCm and Vulkan builds of llama.cpp | [ROCm or Vulkan](ROCm-or-Vulkan) |
| Run speech models (text-to-speech, Whisper) | [Voice and Audio](Voice-and-Audio) |
| Fix something that went wrong | [Troubleshooting](Troubleshooting) |
| Get quick answers | [FAQ](FAQ) |
| Report your card, working or not | [Reporting Your Card](Reporting-Your-Card) |

## Highlights (RX 6800 XT)

- PyTorch 2.10 (ROCm 7.12 nightly) sees the GPU, and fp16 matmul, convolution and attention pass.
- Whisper-small transcribes 19.5 s of speech in **1.17 s** on the GPU.
- llama.cpp's ROCm build is **3.6x to 16.7x faster** than the Vulkan build on long prompts, and **7.9x to 18.4x faster** in deep agent loops. Short chats are about even.
- Voice-cloning text-to-speech (Chatterbox Turbo) starts speaking in **0.91 s** and runs about 2.7x faster than real time, once one setting is changed. See [Voice and Audio](Voice-and-Audio).

## Wiki or docs folder?

The wiki explains things in plain English. The exact steps, numbers and evidence live in the repo's [`docs/` folder](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs), and that's the source of truth. If the two ever disagree, trust `docs/` and open an issue so the wiki gets fixed.

| Doc | What's in it |
|---|---|
| [SETUP.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/SETUP.md) | Step-by-step install |
| [BENCHMARKS.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/BENCHMARKS.md) | All measured results and test conditions |
| [ROCM-VS-VULKAN.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/ROCM-VS-VULKAN.md) | Full llama.cpp comparison |
| [RESEARCH.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/RESEARCH.md) | Every finding, marked confirmed, unverified or wrong |
| [KNOWN-ISSUES.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/KNOWN-ISSUES.md) | Risks, quirks and open questions |
| [TEST-REPORTS.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/TEST-REPORTS.md) | Results from different cards |
