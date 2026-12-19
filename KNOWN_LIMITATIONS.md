# Known limitations

[日本語](KNOWN_LIMITATIONS.ja.md)

**Read this before using the TAS tools or savestates.** MarioKart8u - TAS tools is an unofficial, experimental fork of Cemu. These limitations are ranked by risk and apply to the TAS and savestate features, not to every feature inherited from Cemu.

## 1. Crashes and data loss are possible (critical)

The emulator may freeze, crash or fail while capturing or restoring a savestate, without warning. Back up your Wii U saves and do not rely on a single savestate for important progress. A refused restore does not mean that another attempt is safe.

## 2. Savestates only work within one race (critical)

Capture and restore within the **same Mario Kart 8 race** and the **same emulator session**. Finishing the race, switching races or restarting the emulator makes earlier savestates unusable.

## 3. Mario Kart 8 only (scope)

The TAS, recording and savestate tools are made for offline Mario Kart 8 Time Trials. Other Wii U games are not supported, even if they run normally.

## 4. European and US versions only (scope)

Use a European (EUR/PAL) or US retail copy of Mario Kart 8. Japanese and kiosk/demo versions are blocked. The right region alone does not guarantee that telemetry or savestates work: the installed update matters too (see item 8).

## 5. Vulkan on an NVIDIA GPU (tested setup)

Select **Vulkan** in the graphics settings: savestates do not work with OpenGL. Only NVIDIA GPUs have been tested. AMD and Intel GPUs may work but are not supported in this alpha.

## 6. Disable every graphic pack (savestate safety)

Turn off **all graphic packs**, including resolution, performance and mod packs and the included **Time Trial Ghost Library**, before using savestates, then restart the game. Packs can change game code or GPU resources and make a capture or restore fail. Recording from launch refuses to start while any pack is active.

## 7. Online play is disabled (by design)

Mario Kart 8 online features are disabled: no matchmaking, leaderboards or ghost downloads. Ghost files you obtained legitimately can be added with **TAS > Import Time Trial ghosts...**; the game shows them while the ghost library pack is enabled (see the user guide).

## 8. Check the installed update and DLC (compatibility)

Recommended setup: the European version with **update v81** and the DLC installed. Telemetry is fully supported on European v81; European v64 and the US version with update v81 or without updates (v1) are also recognized but less tested, and other updates show telemetry as unsupported.

The Time Trial ghost library works on European and US v81 only, and has been tested in game on European v81 only. Recording from launch works on European v81 only.

Check the installed update in the emulator's game list: the **Version** column shows it (for example v81), and the **DLC** column shows installed DLC. Use only copies of the game and its add-on content that you own.

## 9. A capture can be refused at some pause points (workaround)

If capturing a savestate fails while paused, read the message, press **F8** once to advance one VSync, wait for the full pause, then try once more. This clears some temporary refusals, not all. If a restore fails partway and the emulator blocks resuming, restart the game instead of retrying.

---

**Checklist:** back up your saves; use a European or US Mario Kart 8 (EU v81 + DLC recommended), offline Time Trial, Vulkan on NVIDIA and no graphic packs; capture and restore before the finish line, in the same race and session. When reporting a problem, include the version, title ID, installed update, the exact error and how to reproduce it. Never include keys, game files or personal saves.
