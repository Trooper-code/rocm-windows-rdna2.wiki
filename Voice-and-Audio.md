# Voice and Audio

What happened when speech models ran on ROCm PyTorch on the RX 6800 XT. All of this was measured on one machine on 2026-12-11, in an environment built from the same nightly wheels as Part 1 of setup. Full numbers: [BENCHMARKS.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/BENCHMARKS.md#voice-models-on-rocm-pytorch).

## Short answer

| What you want | What worked best | Why |
|---|---|---|
| Text-to-speech with voice cloning | **Chatterbox Turbo on ROCm, fp32, MIOpen off** | First audio in 0.91 s, about 2.7x faster than real time, clean speech |
| Speech-to-text | **whisper.cpp with Vulkan** | Faster than Whisper large-v3-turbo on ROCm PyTorch, with half the VRAM |

Speed here is the **real-time factor (RTF)**: the time it takes to make the audio, divided by the audio's length. Below 1.0 is faster than real time. Chatterbox Turbo's RTF was 0.36, so 10 seconds of speech took about 3.6 seconds.

## The one setting that matters

Put this near the top of your script, before you load the model:

```python
import torch
torch.backends.cudnn.enabled = False
```

On AMD, this switch controls **MIOpen**, AMD's convolution library. For audio models, MIOpen stops to search for a kernel every time it sees a new input length, which added 3.6 to 4.2 seconds to each new sentence. With it off, PyTorch uses rocBLAS directly and that step took about 0.2 s. The warm RTF went from 1.16 (slower than real time) to 0.36.

## Other things we learned

- **fp16 can break speech models.** Chatterbox in fp16 produced garbled audio, and Qwen3-TTS in fp16 crashed with `hipErrorLaunchFailure`. fp32 works. **bf16 worked** for Qwen3-TTS.
- **VRAM isn't fully returned until the process ends.** After deleting the model and calling `torch.cuda.empty_cache()`, 2.4 to 3.2 GB stayed in use. Ending the Python process freed it almost instantly. If you switch between a speech model and an LLM, run the speech model in its own process.
- **An LLM and a speech model can share the card.** A llama.cpp ROCm server with a 4B model and Chatterbox Turbo ran together with no errors, using 10.1 of 16 GB.
- **Watch your installs.** `chatterbox-tts` 0.1.7 pins `torch==2.6.0`, which replaces the ROCm build. Install its other dependencies first, then `chatterbox-tts` with `--no-deps`, then check that `torch.__version__` still contains `+rocm`.

## What didn't make the cut

| Model | Result |
|---|---|
| Chatterbox 0.1.7 (original) | Worked, but slower than real time (RTF 1.79) |
| Qwen3-TTS 0.6B | Worked in bf16, but slow (RTF 2.8) |
| Whisper large-v3-turbo on ROCm PyTorch | Worked, but slower than whisper.cpp on Vulkan and used twice the VRAM |

If you get a different speech model running, please [report it](Reporting-Your-Card).
