# Quick Start

This walks you from a set of DAT files to a fixed collection. Every step that changes files has a preview first.

## 1. Prepare three folders

| Folder | What goes there |
|---|---|
| **DAT folder** | Your `.dat` files. Subfolders are allowed and meaningful — e.g. `ROMS\`, `No-Intro\`, `1G1R\`. Each subfolder becomes a group in the tree and a level in the priority order. |
| **ROM folder** | The root of your collection. ROM Helper builds the structure below it. It can be a local disk or a NAS share. |
| **ToSort** | Incoming files and everything ROM Helper cannot identify. New dumps you want sorted go here. |

**Tip — workspace folder:** if you keep everything under one folder with the subfolders `Emulatory`, `roms`, `bios`, `dat` and `to sort`, enter it in **Workspace (main folder)** at the top of the window and all paths are filled in at once.

## 2. Set the paths

On the **Collection (DAT)** tab fill in **DAT folder**, **ROM folder** and **ToSort (unknown)**. Next to each path, the storage selector tells ROM Helper what kind of drive it is — **Auto**, **🌐 NAS/network**, **⚡ SSD/NVMe** or **💽 HDD**. It controls how many files are read in parallel (see [[Performance, NAS and RAM Disk|Performance-NAS-and-RAM-Disk]]).

## 3. Load the DATs

Click **📋 Load DATs**. The DAT tree appears within seconds, without reading your collection. Parsed DATs are cached, so the next start is fast even with hundreds of DATs on a NAS.

## 4. Decide how the collection should look

- **Tools → Global DAT settings…** — the storage format (e.g. *AUTO by system*: disc → CHD, GameCube/Wii → RVZ, cartridge → ZIP) and the folder names per system (full DAT names like `Sony - PlayStation 2`, or EmulationStation names like `ps2`).
- **Right-click a folder → ⬆ / ⬇** (or **Ctrl+↑ / Ctrl+↓**) — order your DAT folders by priority. The folder **higher up holds the physical files**; identical games in lower folders become hardlinks. A typical order is `ROMS` → `No-Intro` → `1G1R`.
- **Tick or untick DATs** in the tree to include or exclude them from scanning and fixing.

Details: [[DAT Settings and Hierarchy|DAT-Settings-and-Hierarchy]].

## 5. Scan

Click **🔍 Scan and report**. The first scan reads every file once and can take a long time for a large collection, especially on a NAS. You can cancel at any time — what was read is saved and the next scan continues from there. Afterwards every DAT shows its counts, and the colours tell you the state (green = complete, yellow = needs fixing, red = missing).

## 6. Preview the fixes

Click **🔎 Find fixes**. ROM Helper computes the complete plan from the index and **changes nothing on disk**. Read the summary and the log: what will be linked, moved, renamed, repacked, converted, rebuilt, deleted or sent to ToSort.

## 7. Apply

Click **🔧 Fix (apply)** and confirm. The fix runs in two stages:

1. **Fast operations in all folders** — hardlinks, moves and renames.
2. **Slow operations** — conversions and CHD rebuilds.

You can press **⛔ Cancel** at any time. The current game is finished, progress is saved, and the next **Fix** resumes where it stopped — no rescan needed.

## 8. Day-to-day use

Drop new files into **ToSort**, then **🔍 Scan and report** → **🔎 Find fixes** → **🔧 Fix (apply)**. Only the new files are read.
