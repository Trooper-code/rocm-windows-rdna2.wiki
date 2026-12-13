# ROCm or Vulkan?

llama.cpp ships two GPU builds that run on AMD cards on Windows: **Vulkan** (works everywhere, no setup) and **ROCm** (needs Parts 2 and 3 of setup). Which should you use?

## Short answer

| What you do | Use | Why |
|---|---|---|
| Long prompts: big documents, code files, long chats | **ROCm** | 3.6x to 16.7x faster at reading the prompt (4K to 16K tokens) |
| Agents and tool loops (the history keeps growing) | **ROCm** | 7.9x to 18.4x faster to start answering in later rounds |
| Short chats | Either | Generation speed is close: from 12% slower to 25% faster, depending on the model |
| You don't want any setup | Vulkan | It just works, and it's fine for short prompts |

ROCm also starts answering sooner on short prompts: 29% to 56% lower time to first token across all four test models.

## Why the gap is so big

Long prompts are slow on Vulkan because **Vulkan's Flash Attention kernel slows down sharply at long context on RDNA2**. It isn't a CPU fallback: we checked that attention runs on the GPU in both builds.

Turning Flash Attention off on Vulkan (`-fa off`) closes most of the gap in `llama-bench`. In `llama-server` at 32K context, though, turning it off made **both** builds slower. That's not explained yet.

## A real example

A 7B model in a 6-round agent loop, where each round adds a tool output to the history:

- **ROCm:** 38.9 s total. Round 6 starts answering after 16.2 s.
- **Vulkan:** 504.4 s total. Round 6 starts answering after about 5 minutes.

## Fine print

All numbers come from **one machine** (RX 6800 XT, Ryzen 7 7800X3D), llama.cpp **b12921**, four models, median of 3 interleaved runs. Your results will differ. Newer releases (b13132 was tested) work with the same ROCm setup but haven't been benchmarked. Full tables, method and caveats: [ROCM-VS-VULKAN.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/ROCM-VS-VULKAN.md).
