# Core Concepts

## DAT tree → ROM tree

A **DAT** file lists every game of a set, with the exact file names and checksums of each file. ROM Helper mirrors your **DAT folder** onto your **ROM folder**:

```
DAT folder                         ROM folder
├─ ROMS\                           ├─ ROMS\
│  ├─ Sony - PlayStation 2.dat  →  │  ├─ ps2\            (EmulationStation names)
│  └─ Nintendo - SNES.dat       →  │  └─ snes\
├─ No-Intro\                       ├─ No-Intro\
│  └─ Nintendo - SNES.dat       →  │  └─ snes\
└─ 1G1R\ …                         └─ 1G1R\ …
```

- The **folder name per system** is either the name from the DAT header (e.g. `Sony - PlayStation 2`) or the short EmulationStation name (`ps2`, `psx`, `dreamcast`, …). You choose this in the DAT settings.
- The DAT's group folder (`ROMS`, `No-Intro`, …) is kept in the ROM tree, so different sets of the same system never mix.
- Any DAT can be given its **own target folder** instead (e.g. build a set directly into an existing `ps2` folder).

## ToSort

**ToSort** is the inbox and the lost-and-found:
- put new, unsorted files there — the next fix moves what it recognizes into place;
- files that match no DAT go there (option **unknown → ToSort**), keeping their subfolder structure;
- originals replaced by fan translations are kept in `ToSort\translated\<system>`.

You can have several ToSort folders (right-click the ToSort entry in the tree → *Add another ToSort folder…*). ROM Helper never empties ToSort on its own. The only exceptions are files whose verified identical copy is already in place (option **delete ToSort files already in place**) and leftovers of a finished conversion.

**`ToSort\cues` is a protected cue library.** Put Redump cue-sheet packs (zipped or loose `.cue`) there. A fix **copies** a cue sheet from it when a game needs one (for example a lone `.bin` without its `.cue`), but never moves, repacks or deletes anything in that folder.

**Front-end files are not games.** Media folders and files of RetroBat/EmulationStation (`images`, `videos`, `manuals`, `snap`, `wheel`, `gamelist.xml`…) are recognized and left alone. They are never converted or sent to ToSort.

## The index

ROM Helper keeps a local database (`chd_buddy_index.sqlite3`, next to the exe) with the size, date and checksums (CRC32, MD5, SHA-1) of every file it has seen, including the members of ZIP/7z archives and the data checksum inside each CHD.

- A file is read **once**. As long as its size and date do not change, it is never hashed again.
- After a scan, **the index is the source of truth.** *Find fixes* and the planning part of *Fix* work from the index instead of asking the disk about every file. This keeps things fast on a NAS.
- Every operation of a fix updates the index immediately. A fix therefore does not need a rescan, and an interrupted fix can resume.
- A file moved by hand (same name, size and date) is recognized without re-reading it.

## Game states and colours

| In the tree / game list | Meaning |
|---|---|
| **Green** / ✅ complete | All files of the game are in place with the correct names (or a matching CHD/RVZ). |
| **Yellow** / 🔧 to fix | The game can be completed from files you have: wrong name, wrong place, wrong format, still inside an archive, or buildable by conversion. |
| **Red** / ⛔ missing | At least one file is not available anywhere in your collection or ToSort. |
| ◐ incomplete | Some files of the game are present, some are missing. |
| 🧩 | The CHD has the right data but the **wrong container** (e.g. a DVD game packed as CD) — it will be rebuilt. |
| 🌐 | A fan translation has been swapped in for this game. |

Use **Show:** above the game list to filter by these states, and **Sort games:** to sort alphabetically or by size.

## One physical copy per game (hierarchy)

When several DATs contain the same game — for example a full Redump PS2 set, a No-Intro set and a 1G1R selection — ROM Helper stores the file **once** and gives the other DATs **hardlinks**.

- **Which copy is physical** is decided by the order of your DAT folders: the **highest folder in the tree that has the game** keeps the real file, and lower folders link to it. With `ROMS` → `No-Intro` → `1G1R`, a game that is in ROMS lives in ROMS. A game missing from ROMS lives physically in No-Intro, and 1G1R links to it.
- What counts is **identical content** (the checksums), not the DAT or system name. For example, an Xbox 360 game listed by a RetroBat folder DAT and the same game in your Redump set become one file plus a hardlink. Identical files inside one folder, or even inside one DAT, are linked as well.
- **Hardlinks** look like normal files to every emulator and front-end. They need no administrator rights and work on NAS shares. They only work **within one drive / network share**, so keep the whole ROM folder on one volume. If a link cannot be created, nothing is copied and that spot stays empty.
- A folder can opt out with **always physical copies** in its folder settings.

## Storage formats

| Format | Use |
|---|---|
| **keep as is** | No conversion. |
| **AUTO by system** | disc → **CHD**, GameCube/Wii → **RVZ**, cartridge → **ZIP**. Systems whose emulators cannot read CHD or ZIP (Xbox, Xbox 360, PS3) stay as they are. If a DAT comes with a RomVault **JSON sidecar**, its group decides: **Redump** → CHD (or ISO where CHD is not supported), **No-Intro** → ZIP. When the same disc exists in a Redump set (as CHD) and a No-Intro set, the No-Intro entry links to the CHD instead of storing a second copy as ZIP. |
| **extracted** | Loose files, multi-file games in a per-game subfolder. |
| **ZIP** / **7z** | One archive per game. ZIPs are always written as **TorrentZip**: the same content always produces the very same bytes, identical to RomVault's output. That lets the same ZIP in two DATs be stored once and hardlinked. |
| **CHD** | Disc systems (needs chdman). |
| **RVZ** | GameCube / Wii (needs DolphinTool). |

Layout rule: **single-file games are stored flat** (`Game.chd`, `Game.rvz`, `Game.iso`). **Multi-file games** (bin/cue, gdi) go into a per-game subfolder when *multi-file games in a per-game subfolder* is on. A single file wrapped in its own folder (`Game\Game.rvz`) is flattened by a rename.

Conversions only happen when **convert to target format** is ticked for the fix. Each one is verified before the source is removed.

## Arcade sets

For arcade DATs with parent/clone information (FinalBurn Neo, MAME), you choose the set format per DAT:
- **split** (default) — a clone ZIP contains only the ROMs that differ from its parent;
- **non-merged** — every set is complete on its own;
- **merged** — clones are stored inside the parent's ZIP.

BIOS sets are always kept as separate ZIPs.

**CHD disks in arcade DATs** (`<disk>` entries, e.g. MAME / Naomi, Arcade1TB-style sets) are matched by the SHA-1 stored in the CHD header. A disk named like its game is stored as `<game>.chd`; otherwise it goes into the game's folder: `<set>\<disk>.chd`.
