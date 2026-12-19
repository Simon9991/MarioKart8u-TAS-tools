# Changelog

[日本語](CHANGELOG.ja.md)

## 0.4.0-alpha.1

New features. Read the [user guide](https://github.com/Simon9991/MarioKart8u-TAS-tools/blob/main/USER_GUIDE.md) for setup and controls.

- **Time Trial ghost library** (European and US v81): every Time Trial finish is kept, including runs slower than your personal best. Watch or race up to six recordings together, choose which ghost the camera follows and switch with L or R. **TAS > Import Time Trial ghosts...** adds ghost files and **TAS > Ghost names and colors...** labels them. It needs the **Time Trial Ghost Library** graphic pack, now included in the ZIP: enable it under **Options > Graphic packs > Mario Kart 8 > Mods**. Tested in game on European v81 only.
- **On-screen display**: **View > MK8 input display (on screen)** and **View > MK8 speed and boost (on screen)** show your inputs and kart speed in the game picture, with a choice of corner, size and kart.
- **Telemetry**: the US version with update v81 is now recognized. New speed, movement and input values, with an explanation when you hover each one.
- **Recording from game launch** (experimental, European v81): a launch project can be replayed after restarting the emulator. It requires no active graphic pack.
- **Savestate files**: exported savestates import more reliably later in a race, and refusals name the file involved. Savestate files from earlier versions may be refused.

## 0.3.0-alpha.2

Packaging fix for 0.3.0-alpha.1, with the same features: the release ZIP now includes `README.md`, `README.ja.md` and `USER_GUIDE.ja.md`, which were missing.

## 0.3.0-alpha.1

First public alpha of MarioKart8u - TAS tools. Read [KNOWN_LIMITATIONS.md](https://github.com/Simon9991/MarioKart8u-TAS-tools/blob/main/KNOWN_LIMITATIONS.md) before using savestates.

- **Savestates**: eight in-memory slots (F5 capture, F9 restore) within the same race and session, checked byte for byte when restored, with an adjustable memory budget and `.cemustate` export and import.
- **Pause and frame step**: F7 pause and resume, F8 one emulated VSync, batches of 1 to 600 VSyncs, and reduced emulation speed.
- **TAS input**: held inputs for the sideways Wii Remote, GamePad, Pro and Classic controllers, precise sticks, Mario Kart 8 driving shortcuts, mirrored steering and input presets.
- **Recording and replay**: TAS projects record GamePad input from a protected starting savestate, replay it and branch new attempts, with autosave. Replays are not yet guaranteed to be identical every time.
- **Telemetry**: a read-only panel, sampled while paused, with mini-turbo charge and level, fast-charge steering, speed, ground contact, hop phase and race clock. Recommended on European v81; European v64 and US v1 are also recognized.
- **Offline only**: online features are disabled for European and US Mario Kart 8, and Japanese and kiosk versions are blocked. Automatic updates are disabled.
