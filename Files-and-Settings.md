# Files and Settings

## Next to `ROM Helper.exe`

The program is portable — everything it needs is kept in its own folder.

| File / folder | Content | Safe to delete? |
|---|---|---|
| `chd_buddy_settings.json` (+ `.bak`) | All settings: paths, fix options, RAM disk, compression, language, emulator choices. | You lose your settings. |
| `chd_buddy_index.sqlite3` | **The checksum index** of your whole collection. | Yes, but the next scan re-reads **every** file — hours for a large NAS collection. Back it up instead. |
| `dat_parse_cache\` | Parsed DATs, one file per DAT, so startup is fast. | Yes — rebuilt from the DATs. |
| `report_states\` | The last report per DAT (counts and colours shown at startup). | Yes — recomputed from the index. |
| `logs\` | A log file for every scan, *Find fixes* and fix, plus *Export lists* output. | Yes (old logs). |
| `bios_manifest.json` | BIOS definitions and per-emulator install rules. | Recreated with defaults. |
| `libretro_cache\` | Cached thumbnail lists for icon creation. | Yes. |
| `emu_versions.json` | Installed emulator versions (Updates tab). | Versions show as unknown until the next update. |
| `chd_buddy_crash.log` | Technical details of unexpected errors. | Yes. |

> **Edit `chd_buddy_settings.json` only while the program is closed.** The program writes its settings when it exits, so edits made while it runs are overwritten.

## In the DAT folder

| File / folder | Content |
|---|---|
| `_reguly.json` (+ `.bak`) | Rules: global, folder and DAT settings, ticked/unticked DATs, target folders, pins. Written atomically with a backup. |
| `_kolejnosc.json` | The order (priority) of your DAT folders. |
| `_priorytet.txt` | Order of DATs of one platform **inside a single folder** (set in the dependencies window). |
| `cues\` | Redump cue sheet packs for **Rebuild CHD from cue** (may stay zipped). |

## In ToSort

| Folder | Content |
|---|---|
| `cues\` | **Protected cue library** — Redump cue-sheet packs (zipped) and loose `.cue` files. Fixes copy from it; nothing in it is ever moved or deleted. |
| `translated\<system>\` | Originals replaced by fan translations. |

## In the ROM folder

| File | Content |
|---|---|
| `translations.json` | Which games have been swapped for fan translations, and with what (by SHA-1). |

## What to back up

1. `_reguly.json`, `_kolejnosc.json` (and `_priorytet.txt` if you use it) — your whole organisation.
2. `chd_buddy_settings.json` — your program settings.
3. `chd_buddy_index.sqlite3` — saves you a full rescan.
4. `translations.json` — your translation choices.

The DATs and your ROMs are, of course, the rest.

## Moving to another PC

Copy the whole program folder, including the index and settings. As long as the collection paths (drive letters, NAS share names) are the same, ROM Helper carries on without rescanning.
