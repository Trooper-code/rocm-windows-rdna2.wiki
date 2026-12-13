# Supported Cards

## Confirmed

| Card | Chip | Status |
|---|---|---|
| RX 6800 XT | gfx1030 | **Confirmed working** (Windows 11, Adrenalin 26.9.1 / driver 32.0.21045.9003) |

That's the only confirmed card so far. **If you have another RDNA2 card, please try it and [report back](Reporting-Your-Card)**, even if it fails.

## Other RDNA2 cards

The nightly builds used here are AMD's **gfx103X** family (`gfx103X-dgpu`), which covers RDNA2 desktop cards. Which exact chips inside that family work on Windows hasn't been tested yet.

| Cards | Chip | Expectation |
|---|---|---|
| RX 6800, RX 6900 XT, RX 6950 XT | gfx1030 | **Very likely.** Same chip as the confirmed 6800 XT. Unverified. |
| RX 6700, RX 6700 XT, RX 6750 XT | gfx1031 | **Unknown.** Not tested here. Someone has run vLLM with ROCm on Windows on a [6750 XT](https://forum.level1techs.com/t/guide-poc-native-vllm-rocm-7-15-on-windows-11-for-amd-rx-6750-xt-rdna2-no-wsl2-54-2-tok-s/253889) with a different, self-built route. |
| RX 6600, RX 6600 XT, RX 6650 XT | gfx1032 | **Unknown.** Not tested. |
| RX 6400, RX 6500 XT | gfx1034 | **Unknown.** Not tested. These have only 4 GB of VRAM, which limits what you can run anyway. |

## How to check your chip

After Part 2 of setup, run `hipInfo.exe` and look at the `gcnArchName:` line. Without the runtime, look up your card name in the table above.

## Integrated graphics

Ryzen 7000 and newer CPUs have a small integrated GPU (for example gfx1036). ROCm lists it as a second device. Keep your work on the real card with:

```bat
set HIP_VISIBLE_DEVICES=0
```

In PowerShell: `$env:HIP_VISIBLE_DEVICES = "0"`.
