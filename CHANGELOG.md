# Changelog

[日本語](CHANGELOG.ja.md)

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
