# Attribution and source provenance

Cemu TAS is an unofficial derivative of [Cemu](https://github.com/cemu-project/Cemu). Cemu's Mozilla Public License 2.0 is retained in LICENSE.txt; existing file-level copyright/license notices remain in place.

**Cemu TAS tools lead developer: Simon BERNABEU.** See [CREDITS.md](CREDITS.md). This identifies the fork's TAS-tool leadership without replacing the original Cemu authors or upstream contributors.

The initial import came from a user-provided Cemu 2.6 TAS working tree through v63.1. Its local Git HEAD was accbc88cdb9f74e4911dd2b095075f268e4c97ee, with additional uncommitted changes. That identifier describes the supplied local lineage, not a verified upstream release commit. The fresh repository intentionally starts from the complete imported source snapshot.

Dependencies remain pinned as Git submodules using the supplied .gitmodules and original Gitlink hashes. Other vendored components retain their own notices. Checkpoint XXH64 uses the vendored xxhash header and license in src/Cafe/Checkpoint/vendor.

Runtime archives, unverified shared fonts, console keys, games, user settings, dumps, recovery captures, installers and old binaries are excluded from Git and package allowlists. Existing local copies were preserved in the backup.

Public Windows binaries are distributed without source, an arrangement approved privately by the Cemu lead maintainers (see docs/RELEASE_CHECKLIST.md). Each package still ships LICENSE.txt, dependency pins and the available third-party license notices.
