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

### Recording from game launch (experimental)

A launch project starts recording when the game boots, so it can be replayed after restarting the emulator. It needs the European version with update v81, one Wii U GamePad as player 1, the **Single-core recompiler**, Vulkan, 100% speed and **no active graphic pack**, including the ghost library pack.

1. With the game closed, open **TAS > TAS Project (record / replay)**, choose **Record from launch...**, pick a new project file, then start the game. Drive a solo Time Trial without a racing ghost.
2. During the race, choose **Finish and save at next VSync**. The project stores the inputs and a snapshot of the race clock, kart position and speed.
3. To replay, restart the emulator with the same game, update, DLC, settings and save data, open the project, choose **Replay from launch**, then start the game. The replay pauses at the first difference or at the saved point. **Cancel pending launch** cancels a recording or replay that has not started yet.

Launch replays can still differ between runs. Check items yourself: they are not part of the comparison.

## Telemetry

**View > MK8 telemetry (experimental)** shows read-only values for your kart. They update only when the game is fully paused; while it runs, the panel shows the last paused sample. Changing TAS inputs while paused does not update the values until you press F8. **Copy stats** copies everything shown.

Supported game versions: **European v81** (recommended). European v64 and the US version with update v81 or without updates (v1) are also recognized but less tested. Other versions show as unsupported. Hover a value to see what it measures; values marked **raw** are internal game units.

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

## On-screen display

**View > MK8 input display (on screen)** and **View > MK8 speed and boost (on screen)** draw your controller inputs and kart speed inside the game picture while it runs. **View > MK8 on-screen display options** sets the corner, the size, and which kart to follow: yours, or the ghost in Time Trials. The display uses the same game versions as telemetry and dims when it cannot refresh a value.

## Time Trial ghost library

The ghost library keeps every Time Trial finish, including runs slower than your personal best, and lets you watch or race up to six recordings together. It works on the European and US versions with update v81. It has been tested in game on the European version only.

### Enable the graphic pack

The ghost library needs the **Time Trial Ghost Library** graphic pack, included in the ZIP under `portable/graphicPacks/MK8GhostHistory`.

1. Before starting the game, open **Options > Graphic packs**, then **Mario Kart 8 > Mods**, and tick **Time Trial Ghost Library**.
2. Start the game. If it was already running, restart it: the pack only applies at game start.

Turn the pack off again before using savestates or recording from launch (see [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md), item 6).

### Choose ghosts

Finish a run, choose **Change Course**, and open the same course again. The ghost picker lists your personal best, imported runs and archived finishes for that course.

| In the ghost picker | Action |
| --- | --- |
| GamePad **Minus** on a card | Check or uncheck it (`[ ]` or `[x]`). |
| GamePad **Plus** | Show the next page when there are more recordings. |
| GamePad **Minus** on **Staff Ghost** | Clear all checks for this course. |
| **A** on a card, then **OK** | Start the highlighted recording with every checked one. In **View Ghost**, the camera follows the highlighted one. |
| **L / R** during View Ghost | Switch the camera to another ghost still running. |
| **Plus > Race against Ghost** during View Ghost | Race the same ghosts yourself. |

Card labels: **PB** is your personal best, `R` a recording of yours, `I` an imported or downloaded one, followed by the start of its ID.

### Import, name and share ghosts

- **TAS > Import Time Trial ghosts...** adds one or more ghost files (`.dat` from a Wii U, or `.ctas` from this tool) while the game runs. Reopen the course to see them. If the graphic pack is not active, a warning appears first; tick **Do not show again** to hide it.
- **TAS > Ghost names and colors...** sets a name (up to 24 Latin characters) and a color for each recording of the last opened course. Reopen the course to update the name on the card.
- Archived runs are stored in your MLC folder under `mk8-ghost-history/<title ID>/<account>/`, one folder per recording. To share a run, give the file inside its folder; the other player imports it. A comparison only makes sense on the same course version.
