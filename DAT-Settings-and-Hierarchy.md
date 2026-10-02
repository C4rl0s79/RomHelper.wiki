# DAT Settings and Hierarchy

Settings cascade from general to specific: **global → folder → DAT**. A more specific setting overrides a general one, like in RomVault. After changing settings, run **🔎 Find fixes** and read the preview before applying.

## Global settings

*Tools → Global DAT settings (format / naming / rom_root)…* — defaults for every DAT:

| Setting | Meaning |
|---|---|
| **Storage format** | *keep as is*, *AUTO by system* (disc → CHD, GameCube/Wii → RVZ, cartridge → ZIP; with a RomVault JSON sidecar: Redump → CHD/ISO, No-Intro → ZIP), *extracted*, *ZIP*, *7z*, *CHD*, *RVZ*. See [[Core Concepts|Core-Concepts]]. |
| **Folder names per system** | *from DAT* (the DAT header name, e.g. `Sony - PlayStation 2`) or *EmulationStation* (`ps2`, `psx`, `dreamcast`…). The DAT's group folder is always kept: `ROM folder\ROMS\ps2`. |
| **Separate rom_root** | Build these DATs under a different base folder instead of the main ROM folder. Leave empty for the main one. |
| **multi-file games in a per-game subfolder** | bin/cue and gdi games get their own folder. Single-file games are always flat. |
| **build only complete games** | Assemble a game only when all its files are available. |
| **replace (Japan) versions with translations [T-En]** | Swap in fan translations automatically — see [[Translations and Game Updates|Translations-and-Game-Updates]]. |

## Folder settings

Right-click a folder in the DAT tree → **⚙ Folder settings**. Everything above, applied to all DATs in that folder (an individual DAT can still override), plus:

| Setting | Meaning |
|---|---|
| **DAT role** | **collection (parent/child)** — normal sets. **translations** — every DAT in this folder is a pool of fan-translated variants used to replace games in other DATs; these games are not built as a set of their own. |
| **Override: always physical copies** | DATs in this folder never link to files of DATs higher up — they always get their own physical copy. |

## DAT settings

Right-click a DAT → **⚙ DAT settings…** (or select it and use **⚙ Selected DAT settings…**):

| Setting | Meaning |
|---|---|
| **Target folder** (relative to the ROM folder) | Empty = derived from the structure (`rom_root\…\name`). Set it to build the DAT into an existing folder, e.g. `ps2`. **Suggest** proposes a name. |
| **Layout** | Multi-file games in a per-game subfolder, or flat. |
| **Storage format** | As above. A **child DAT** (lower in the hierarchy for the same platform) inherits its parent's format, because its files are links to the parent's files — change it on the parent. |
| **Arcade set format** | Shown only for DATs with parent/clone data (MAME, FinalBurn Neo): **split** (default), **non-merged** or **merged**. BIOS sets are always separate ZIPs. |
| **skip this DAT** | Not reported, not built. |
| **build only complete games** | As above. |
| **confirmed copies → hardlinks** | Replace physical duplicates by hardlinks. |
| **replace (Japan) versions with translations [T-En]** | As above. |
| **DAT role** | Collection or translation pool. |

**Bulk editing:** select several DATs, right-click → **⚙ Settings**. Tick **change** next to each setting you want to apply to all of them. The rest of each DAT's settings stays untouched.

## Hierarchy: which copy is physical

### Folder order (priority)

The order of the folders in the DAT tree is the hierarchy. Folders are numbered (`📁 1. ROMS`, `📁 2. No-Intro`, …).

- **Right-click a folder → ⬆ Higher / ⬇ Lower**, or select it and press **Ctrl+↑ / Ctrl+↓**.
- The **highest folder that contains a game holds its physical file**. Lower folders with the same game get hardlinks.
- The change applies at once — the DAT order and the fix plan update without a rescan. Run *Find fixes* to see the effect.
- New folders are added at the end and never jump ahead of your order.
- The order is saved in `_kolejnosc.json` in the DAT folder.

Recommended order: the **complete** sets first (e.g. full Redump/No-Intro in `ROMS`), selections after them (`No-Intro`, `1G1R`, Retool). A small selection then never owns files that a big set also needs.

### Dependencies window

**⚙ DAT dependencies (parent/child)…** shows all DATs grouped by **platform**. Which file is physical and which is a link is decided by the folder order and identical content (see above), not by the platform. In this window you can:
- **⭐ Set as parent** — choose which DAT comes first when several DATs of one platform sit in the **same** folder (saved in `_priorytet.txt`); across folders, the folder order decides;
- **🔗 Pin to platform…** — attach a DAT whose name does not reveal its platform (e.g. *FinalBurn Neo - SNES Games* → *Nintendo - Super Nintendo*) so it is grouped with that platform and inherits its storage format;
- **✂ Unpin** — give it back its own platform;
- **📁 Change target folder…** — where the DAT's files physically land.

## Where settings are stored

Rules are saved in **`_reguly.json`** in the DAT folder, together with a backup `_reguly.json.bak`. Writes are atomic: an interrupted save or a dropped NAS connection cannot leave an empty file. If the rules file is unreadable, ROM Helper uses the backup. If there is no backup, it **stops** scanning and fixing with an error instead of falling back to defaults — defaults could send a large part of the collection to ToSort.
