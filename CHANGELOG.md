# Changelog

[日本語](CHANGELOG.ja.md)

## 0.9.0-alpha.1

**Before upgrading from 0.4.0-alpha.1 or earlier**, back up your Wii U saves. Keep your old executable with any older `.cemustate` files. This build cannot load them.

### Resume an offline Time Trial

- **Restore from the course menu or after restarting Cemu.** Capture with F5. After a restart, use the same executable and game setup, enter the same track and press F9.
- **Undo a capture or clear.** Each slot keeps one previous version. Choose **Bring back previous**, then press F9. Quick captures now keep both versions even if you undo before the disk write finishes.
- **Slots save to disk automatically.** Each file can take around 300 MB. Manage storage under **View > Savestate files and memory**. Captures made during menu videos stay in memory only.
- **Savestates include game save data.** Rewinding alone preserves newer progress on disk. A new ghost can replace an older one. A different save from an earlier session stays separate until you choose **Use this save...**. Find backups in the MLC folder under `mk8-save-backup`.
- Improved restore messages and shutdown reliability. Cemu now retries a failed game save write even when the next save contains the same data.

### Inspect your run

- **MK8 telemetry** lets you pin paused samples, review recent events and export selected rows to CSV. While the game runs, the last paused sample is marked stale.
- Inspect pitch, yaw, roll, steering response, contact with the road and walls, course progress, jumps, gliding and boosts. CSV exports include more detail on tricks, hops, slip, wall contact, glide exits and kart stats.
- **Trajectory** compares short predictions with actual steps. The preview hides when movement is too uncertain.
- **Course** lets you select nearby objects and inspect coin holders, collision shapes, panels and short motion forecasts. Both views support plan, elevation and isometric projections.

### European and US v81

Advanced telemetry, course inspection, trajectory previews and recording from launch are now available on both versions. US v81 support is experimental. We tried the telemetry views and a same-race restore in a US Time Trial. Launch replay still needs US testing. Keep each region’s saves and projects separate.

Cross-session restores are experimental. We tested them on European v81 with Vulkan. Restoring after a new personal best still needs in-game testing.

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
