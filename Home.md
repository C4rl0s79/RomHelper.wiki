# ROM Helper — User Guide

**ROM Helper** (formerly *CHD Buddy*) audits, organizes and repairs ROM and disc-image collections against **DAT files** (Redump, No-Intro, 1G1R/Retool, FinalBurn Neo, MAME…).

---

## Required programs

> ⚠️ **Read this before your first scan.**

ROM Helper **does not include** the tools below — it calls them. Install them (or at least put them where ROM Helper can find them) **before your first scan**, otherwise the functions listed in the *"Without it"* column will not work.

| Program | Required? | Why ROM Helper needs it | Without it | Where ROM Helper looks for it |
|---|---|---|---|---|
| **chdman**<br>(part of [MAME](https://www.mamedev.org/release.html)) | **YES** — for every **disc system** (PlayStation, PS2, Dreamcast, Saturn, Sega CD, PC Engine CD, 3DO, Neo Geo CD, CHD arcade…) | **CHD** is a compressed disc-image container and only chdman can read or write it. ROM Helper uses it to **identify** what is inside a CHD (the checksum of the disc data, matched against the DAT), to **check the container type** (a DVD game wrongly packed as CD), to **convert** bin/cue, gdi and iso → CHD, and to **rebuild** broken CHDs. | Disc games stored as CHD **cannot be recognized** (they show as missing or unknown). No conversion to CHD, no CHD repair. Cartridge systems (ZIP/7z) still work. | 1. the path in *Tools → Classic CHD tool… → ⚙ Settings → chdman*<br>2. Windows **PATH**<br>3. next to `ROM Helper.exe` (when started from its own folder) |
| **DolphinTool**<br>(ships with [Dolphin](https://dolphin-emu.org/download/)) | **Only for GameCube / Wii** kept as **RVZ** | **RVZ** is Dolphin's compressed disc format. DolphinTool converts ISO → RVZ and **verifies** the result before the source is removed. | No conversion to RVZ and no RVZ verification. Everything else works. | your **emulators folder**: `<emulators>\Dolphin\DolphinTool.exe` or any subfolder of it. Set the emulators folder on the *Icons & shortcuts* tab or via the workspace folder (see [[Quick Start|Quick-Start]]). |
| **ImDisk**<br>([ImDisk Toolkit](https://sourceforge.net/projects/imdisk-toolkit/)) | Optional (Windows) | Creates a **RAM disk** for temporary files when CHDs are extracted, identified or rebuilt: much faster, and multi-GB temporary files never land on your collection disk. | Temporary files go to a physical disk with enough free space (see [[Performance, NAS and RAM Disk|Performance-NAS-and-RAM-Disk]]). | `imdisk.exe` in PATH or `C:\Windows\System32` (installed by the Toolkit). Creating the RAM disk shows **one UAC prompt**. |
| **7-Zip**<br>(`7z.exe`, [7-zip.org](https://www.7-zip.org/)) | Optional | Only for the **Updates** tab (unpacking emulator downloads delivered as `.7z`) and the classic CHD tool. | Emulator updates shipped as `.7z` fail. **`.7z` files in your collection are still read and repacked** — that support is built in. | PATH, or `C:\Program Files\7-Zip\7z.exe` |

**You do NOT need:** Python, Qt, .NET or any other runtime — the Windows `ROM Helper.exe` is self-contained. **Administrator rights are not required** for normal use: links inside the collection are hardlinks, which work on a regular account.

> **Where to get chdman on Windows:** download the Windows binary package of MAME from [mamedev.org](https://www.mamedev.org/release.html), unpack it, and copy **`chdman.exe`** next to `ROM Helper.exe` (or anywhere in your PATH). You do not need the rest of MAME.
>
> **Antivirus:** some antivirus products quarantine or zero out `chdman.exe`. If ROM Helper says *"No working chdman found"*, add exclusions for `chdman.exe` and for your ROM folder.
>
> **Linux:** `chdman` comes from the `mame-tools` package — see [[Installation|Installation]].

---

## What it does

- **Scans** your collection once and remembers every checksum in a local index — later scans only read new or changed files.
- **Matches** files against your DATs and shows, per DAT and per game, what is complete, what needs fixing and what is missing.
- **Plans fixes** (a preview that changes nothing) and then **applies** them: renames, moves, extracts from archives, links duplicates, converts to the target format and rebuilds broken CHDs.
- **Converts** safely: cartridge → ZIP, disc → CHD, GameCube/Wii → RVZ. Every conversion is verified before the source is removed. ZIPs are written as **TorrentZip**, byte-identical to RomVault.
- **Keeps one physical copy per game.** Other DATs that contain the same game (e.g. a 1G1R set next to a full Redump set) get hardlinks.
- **Works well on a NAS**, even one reached over the internet: after the first scan, planning uses the local index instead of the network.
- **Extras:** fan-translation swapping, updating a game to a newer dump, arcade set formats (split / non-merged / merged), box-art icons and `.lnk` shortcuts, BIOS installer, emulator updater.

## Safety principles

- **Preview first.** *Find fixes* shows the full plan without touching a single file.
- **Nothing is overwritten.** Unknown files go to **ToSort**, never to the recycle bin.
- **Verified before deleted.** Sources are removed only after the new file has been checked (SHA-1 for extracts and ZIPs, round-trip for CHD, DolphinTool verify for RVZ).
- **Cancel any time.** The current game is finished, everything done so far is saved, and the next run resumes where it stopped.

## Contents

1. [[Installation|Installation]] — Windows, Linux, external tools in detail
2. [[Quick Start|Quick-Start]] — from empty folders to a fixed collection
3. [[Core Concepts|Core-Concepts]] — DAT tree, ROM tree, ToSort, index, hierarchy, formats
4. [[The Main Window|The-Main-Window]] — every button and option on the Collection tab
5. [[Scanning and Fixing|Scanning-and-Fixing]] — the scan → find fixes → fix cycle in detail
6. [[DAT Settings and Hierarchy|DAT-Settings-and-Hierarchy]] — formats, folder names, priorities, arcade sets
7. [[Translations and Game Updates|Translations-and-Game-Updates]] — fan translations, newer dumps
8. [[Performance, NAS and RAM Disk|Performance-NAS-and-RAM-Disk]]
9. [[Other Tabs and Tools|Other-Tabs-and-Tools]] — Index, Icons & shortcuts, BIOS, Updates, classic CHD tool, CLI
10. [[Files and Settings|Files-and-Settings]] — what the program stores and where
11. [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]]

> **Interface language:** *Tools → Language / Język…* → **English**, then restart the program. A few newer menu entries may still appear in Polish; this guide gives their English meaning.
