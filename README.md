# MarioKart8u - TAS tools

[日本語](README.ja.md)

Tools for offline Mario Kart 8 tool-assisted experiments on Windows, built on an unofficial fork of the [Cemu](https://github.com/cemu-project/Cemu) Wii U emulator: pause and single-frame step, savestates, held TAS inputs, input recording and replay, read-only race telemetry, an on-screen input and speed display, and a Time Trial ghost library to watch or race up to six recordings together. Inside the app, the emulator still calls itself Cemu TAS.

The fork's source code is not published here. If you would like to see any of it, open an issue to ask and it can be shared with you privately.

> Not affiliated with or endorsed by Nintendo or the Cemu project. This is alpha software: crashes and data loss are possible.

## Download

Get the latest ZIP from the [releases page](https://github.com/Simon9991/MarioKart8u-TAS-tools/releases). Each release lists the SHA-256 of its ZIP in `SHA256SUMS.txt`. To check a download in PowerShell:

```powershell
Get-FileHash .\MK8u-TAS-<version>-windows-x64.zip -Algorithm SHA256
```

Extract the ZIP to its own folder and run `MK8u-TAS.exe`.

## Requirements

- Windows x64.
- Vulkan. OpenGL is not supported for savestates. Only NVIDIA GPUs have been tested.
- Your own European or US retail copy of Mario Kart 8. Recommended: the European version with update v81 and the DLC installed. Japanese and kiosk/demo versions are blocked.
- All graphic packs disabled while using savestates, including the included ghost library pack.

Online play is disabled.

## Documentation

- [USER_GUIDE.md](USER_GUIDE.md): first steps, hotkeys, savestates, TAS input, recording, telemetry, the on-screen display and the ghost library.
- [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md): read this before using savestates.
- [CHANGELOG.md](CHANGELOG.md): what changed in each release.

## Reporting problems

Open an issue on [GitHub](https://github.com/Simon9991/MarioKart8u-TAS-tools/issues) with the bug report form. Never attach game files, keys, console data, Wii U saves or savestates, and check logs for personal information before posting them.

## Credits and license

Lead developer of the TAS tools: **Simon BERNABEU**. Cemu was originally created by Exzap and Petergov, with many upstream contributors. See [CREDITS.md](CREDITS.md), [NOTICE.md](NOTICE.md) and [LICENSE.txt](LICENSE.txt) (Mozilla Public License 2.0). Third-party license notices are in the `licenses` folder of each release ZIP.
