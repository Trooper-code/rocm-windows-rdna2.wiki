# Reporting Your Card

Every report helps, **including failures**. A "this didn't work on my RX 6600" is as useful as a success, because it tells the next person what to expect.

## How

[Open an issue](https://github.com/Trooper-code/rocm-windows-rdna2/issues) or a pull request that adds an entry to [TEST-REPORTS.md](https://github.com/Trooper-code/rocm-windows-rdna2/blob/main/docs/TEST-REPORTS.md).

## What to include

Copy this template and fill it in:

```
### Entry N: <GPU name> (<gfx id>)
- Reported by: <your handle>
- Date: <YYYY-MM-DD>
- Windows: <version / build>
- AMD driver: <version>
- HIP SDK installed: <yes/no>
- PyTorch check (scripts/check-gpu.py): <pass / fail / not run>
- System-wide runtime (hipInfo.exe works from any folder): <pass / fail / not run>
- llama.cpp ROCm build: <pass / fail / not run>
- Notes / errors:
```

## Where to find the details

- **GPU name and chip:** run `hipInfo.exe` and copy the `Name:` and `gcnArchName:` lines.
- **Driver version:** AMD Software, then System, or Device Manager, then Display adapters, then your card, then Driver.
- **Windows build:** press Win+R and run `winver`.
- **Errors:** copy the exact text. Paraphrased errors are much harder to search for.

## Speed numbers (optional)

If you share speeds, include the model file name, quantization, context size and the exact command. Prefer long outputs: speeds measured over a handful of tokens read misleadingly high.
