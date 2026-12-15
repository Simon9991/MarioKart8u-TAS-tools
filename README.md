# MarioKart8u - TAS tools

Windows builds of **Cemu TAS**, an unofficial fork of the [Cemu](https://github.com/cemu-project/Cemu) Wii U emulator with tools for offline Mario Kart 8 tool-assisted experiments: pause and single-frame step, savestates, TAS input recording and replay, and read-only race telemetry.

This repository hosts releases, the changelog and the issue tracker. The fork's source code is not published here.

> Not affiliated with or endorsed by Nintendo or the Cemu project. This is experimental software: crashes and data loss are possible.

## Download

Get the latest ZIP from the [releases page](../../releases). Each release also lists the SHA-256 of its ZIP in `SHA256SUMS.txt`. To check a download in PowerShell:

```powershell
Get-FileHash .\Cemu-TAS-<version>-windows-x64-<commit>.zip -Algorithm SHA256
```

Extract the ZIP to its own folder and run `Cemu-TAS.exe`.

## Requirements

- Windows x64.
- Vulkan. OpenGL is not supported for savestates. Only NVIDIA GPUs have been tested.
- Your own European or US retail copy of Mario Kart 8. No game files, keys or firmware are provided. Japanese and kiosk/demo versions are blocked.
- All graphic packs disabled while using savestates.

Online play is disabled in this build.

## Before you start

Read [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md). Most importantly, a savestate can only be restored in the same race and the same emulator session it was captured in.

## Reporting problems

Open an issue with the bug report template. Never attach game files, keys, console data, Wii U saves or savestates, and check logs for personal information before posting them.

## Credits and license

Cemu TAS tools lead developer: **Simon BERNABEU**. Cemu was originally created by Exzap and Petergov, with many upstream contributors. See [CREDITS.md](CREDITS.md), [NOTICE.md](NOTICE.md) and [LICENSE.txt](LICENSE.txt) (Mozilla Public License 2.0). Third-party license notices ship inside each release ZIP.
