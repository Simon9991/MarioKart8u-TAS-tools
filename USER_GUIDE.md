# User guide

[日本語](USER_GUIDE.ja.md)

Read [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) before using savestates.

## First steps

1. In the input settings, set player 1 to a **Wii Remote with no extension** to use the sideways D-pad TAS controls, or to a **Wii U GamePad** if you want to record and replay inputs.
2. Start an offline Time Trial. On first launch the guide, TAS input, Savestates and telemetry windows open automatically. **View > Reset to Learning layout** brings them back.
3. Prefer D-pad or joystick input. Motion steering is hard to repeat exactly; it is available under **View > Motion controls (advanced)**.
4. Tick **Enable TAS input** in the input window. Held inputs stay held even when the window is hidden. **TAS > Release all TAS controls** or **Disable TAS** stops them.

## Hotkeys

| Key | Action |
| --- | --- |
| F7 | Pause or resume. Wait until the emulator shows it is fully paused before stepping or capturing. |
| F8 | Advance one emulated VSync (one screen refresh). This is not always exactly one game update. |
| F5 | Capture a savestate into the selected slot. |
| F9 | Restore the selected slot. |

## Savestates and recovery

- **TAS > Savestates...** opens the Savestates window. There are eight slots, kept in memory only: they are lost when you close the emulator. Savestates work only **within the same race and the same session**.
- Turn on **View > Savestate files and memory** to show the file and memory options in that window. The slots share a storage budget of 4096 MiB by default, adjustable from 256 to 16384 MiB. Capturing and restoring temporarily need extra RAM on top of that.
- If a capture is refused, the slot keeps its previous content. Press F8 once, wait for the full pause, and try again.
- If a restore fails after it started, resuming is blocked. Restart the game.
- **Export slot to file** and **Import file into slot** use `.cemustate` files, which only work with the same build. Only import files you trust.
- **Preserve slot for recovery** writes a `.cemurescue` backup. It cannot be loaded directly and does not guarantee recovery.

## TAS input

- **View > TAS Input** opens the held-input editor. Precise sticks let you type exact stick values.
- The **Show TAS workbench (presets and shortcuts)** checkbox in that window adds:
  - **Advance N VSyncs**: run 1 to 600 VSyncs, then pause.
  - MK8 shortcuts: coast, accelerate, drift left or right, brake drift, with a steering strength from 0 to 1000.
  - **Mirror X / roll** to reverse steering.
  - Input presets saved as `.tasinput` files.

## Recording and replay

Recording needs a single emulated **Wii U GamePad** as player 1.

1. Pause during a Time Trial (F7), then open **TAS > TAS Project (record / replay)** and choose **New project**. This saves a protected starting savestate.
2. Choose **Record / continue**, then play with F7 and F8. Pause and choose **Finish recording / stop** to keep the attempt.
3. **Replay from start** loads the starting savestate and plays the inputs back.
4. To try another line, pause during a replay, choose **Try a variation**, change the inputs and continue. Each attempt is kept and can be selected again.

Projects are saved as `.tasproj` files, with an autosave every ten seconds. A project stores inputs, not the savestate: after restarting the emulator you can open it, but not replay it. Replays are not yet guaranteed to give exactly the same result every time.

## Telemetry

**View > MK8 telemetry (experimental)** shows read-only values for your kart. They update only when the game is fully paused; while it runs, the panel shows the last paused sample. Changing TAS inputs while paused does not update the values until you press F8. **Copy stats** copies everything shown.

Supported game versions: **European v81** (recommended). European v64 and the US version without updates (v1) are also recognized but less tested. Other versions show as unsupported.

| Value | Meaning |
| --- | --- |
| Mini-turbo charge | Current charge and the next threshold. Level 1 starts above 270, level 2 (the maximum) above 570. This is not a frame count. |
| Mini-turbo level | 0, 1 or 2, read from the game. |
| Soft drift / fast-charge input | **Yes** when your current steering makes the drift charge faster. Full inward steering also counts, so Yes does not mean the angle is optimal. |
| Drive speed | The game's internal speed value, not km/h. |
| Ground contact / airborne | Whether the kart touches the ground. This does not tell you whether a hop will register. |
| Hop phase | Progress of the current hop. It does not guarantee the next hop. |
| Race frame | Race clock divided by 10: a position in race time, not a count of VSyncs or game updates. |
| Race time (simulation) | The game's internal race timer. It can differ from the time shown on screen. |
