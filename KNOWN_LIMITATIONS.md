# Cemu TAS — Known Limitations (Public Alpha)

**Read before using TAS tools or savestates.** This is an unofficial experimental fork of Cemu. The restrictions below are ranked by practical risk and impact. They apply to the TAS/savestate features, not every feature inherited from Cemu.

## 1. Crashes and data loss are possible — critical

Cemu TAS is experimental and may freeze, crash or fail during capture or restore, without warning. Keep backups of valuable Wii U save data and avoid relying on a single savestate for important progress. A rejected restore is not proof that another attempt will be safe.

## 2. Savestates cannot be restored across races or after finishing — critical

Capture and restore within the **same active Mario Kart 8 race**, in the **same emulator session**. Crossing the finish line or switching races changes game/native state; restoring an earlier savestate is unsupported and may fail. Do not expect a savestate to return you to the previous race after you finish.

## 3. TAS and savestates are for Mario Kart 8 only — required scope

These experimental TAS, movie and savestate tools are **not general-purpose Cemu features**. Other Wii U games are not supported, even if they launch normally in the emulator. The intended use is offline Mario Kart 8 Time Trials.

## 4. Only European and US Mario Kart 8 releases are admitted — required scope

Use a **European (EUR/PAL)** or **United States (USA)** Mario Kart 8 retail game. This fork blocks known Japanese-region MK8 and kiosk/demo releases. Exact game title, update and executable compatibility still matter; a matching region alone does not guarantee telemetry or a restorable savestate.

## 5. Use Vulkan on an NVIDIA GPU — supported test configuration

Select **Vulkan** under Cemu's graphics settings. The savestate implementation requires Vulkan; **OpenGL is not supported for savestate capture/restore**. The validated Windows x64 configuration uses an **NVIDIA GPU**. AMD and Intel graphics have not been qualified for this TAS alpha; do not assume they work reliably.

## 6. Disable every Graphic Pack — savestate safety

Turn off **all Graphic Packs**, including graphics, resolution, performance and mod packs, before testing savestates. Packs can change game code, GPU resources or recorded configuration; changes can invalidate a capture or cause a restore to fail. No enabled Graphic Pack is certified safe for these alpha savestates.

## 7. Online functionality is disabled — by design

Mario Kart 8's guest online/network functions are disabled in this fork; do not expect online matchmaking, leaderboards or ghost downloads to work. **Compatible, legitimately obtained ghost files may be installed manually into the appropriate game's `mlc01` save directory**. This is a manual offline workflow; simply copying a file into the `mlc01` root is not sufficient.

## 8. Updates and DLC: verify the exact installed version — compatibility

For the intended testing baseline, use **Mario Kart 8 update v64 with the matching DLC installed**. This is a **recommended alpha setup**, not a universal hard requirement: telemetry currently also recognizes **European v81** and **USA base v1** with the exact verified executable hashes. An unsupported USA update still has no telemetry mapping.

Some game-image collections may claim to include updates and DLC alongside a `.wux` image, but a `.wux` filename alone **does not prove** which update or DLC Cemu actually loads. Check the effective title/update version and installed DLC in Cemu. Use copies of games and additional content you are entitled to use.

## 9. A capture may be refused at a particular pause boundary — workaround

If saving a savestate fails while the game is paused, inspect the error, **advance one emulated VSync using F8**, wait until the emulator is fully paused again, then retry once. This can clear a transient unsupported capture boundary; it **does not fix all errors**. Do not force repeated restores after a partial-load failure. Restart the title if Cemu explicitly blocks resuming.

---

**Practical checklist:** Back up saves; choose EUR/USA MK8, offline Time Trial, Vulkan/NVIDIA and no Graphic Packs; confirm update/DLC; capture and restore before the finish line, in the same race and session. Report failures with version, title ID, selected update, exact error and reproduction steps. Do not include console keys, game dumps or personal save data in public bug reports.

**Credits:** Cemu TAS tools — lead developer **Simon BERNABEU**. This attribution does not replace the original Cemu authors' and contributors' credits or license notices. See `CREDITS.md` and `LICENSE.txt`.
