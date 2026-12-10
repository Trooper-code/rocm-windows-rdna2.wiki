# Troubleshooting

Find your symptom below. The full list, with open questions, is in [KNOWN-ISSUES.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/KNOWN-ISSUES.md).

## Setup

**"UV is not installed or not in PATH" right after installing uv**
Close the terminal window completely and open a new one. Windows only picks up the new PATH in new windows.

**`$env:NAME = "x"` fails after `activate.bat` with "The filename, directory name, or volume label syntax is incorrect"**
`activate.bat` drops you into a cmd-style prompt. Use `set NAME=x` instead.

**The `activate.bat` banner shows the wrong GPU or Python version**
The banner is hardcoded text. Check the real values with `hipInfo.exe` and `python --version`.

## PyTorch

**"Torch not compiled with CUDA enabled", or PyTorch runs on the CPU**
The environment isn't active, so a normal Python is being used. Run `activate.bat`. Your prompt should start with `(.venv-nightly)`.

**PyTorch stopped using the GPU after installing another package**
Some packages pull in the normal CPU-only PyTorch and replace the ROCm one. Check with:
```bat
python -c "import torch; print(torch.__version__)"
```
The version should contain `+rocm`. If it doesn't, run the setup again.

**`torch.version.hip` says 7.2.0 but the environment is ROCm 7.12**
Cosmetic. The GPU still works.

**Warning: "xnack 'Off' was requested for a processor that does not support it"**
Harmless on RDNA2.

**Warning: "Torch was not compiled with memory efficient attention"**
Expected. This build has no memory-efficient or flash attention, so attention uses a slower fallback. It works, but uses more VRAM on long sequences.

## llama.cpp

**`llama-cli --list-devices` prints `(none)`**
The official ROCm zip doesn't include `rocblas.dll` or `hipblas.dll`. Do Part 2 of setup (the system-wide runtime), then open a **new** terminal.

**Two GPUs show up**
The second one is your Ryzen CPU's integrated graphics. Run `set HIP_VISIBLE_DEVICES=0` before starting llama.cpp.

**VRAM is almost full with a small model**
Your context size is probably set to the model's maximum (for example 131,072). The whole context is reserved up front. Lower it with `-c 32768` or similar.

**Long prompts are very slow**
You're probably on the Vulkan build. See [ROCm or Vulkan](ROCm-or-Vulkan).

**Log says "Flash Attention over K/V rows is assigned to device CPU"**
Harmless. Attention still runs on the GPU. Only an optional NVIDIA-only variant is turned off.

**A follow-up message reprocesses the whole conversation in `llama-server`**
This happens when the new prompt is more than 10x longer than the cached one. Send `"id_slot": 0` in the request, or start the server with one slot (`-np 1`).

## Still stuck?

[Open an issue](https://github.com/Trooper-code/rocm-windows-rdna2/issues) with your card, driver version, Windows build, what you ran, and the **exact** error text.
