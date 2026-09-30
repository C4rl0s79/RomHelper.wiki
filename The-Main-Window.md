# The Main Window

The program has five tabs: **Collection (DAT)** (where you spend most of your time), **Index**, **Icons & shortcuts**, **BIOS** and **Updates** (see [[Other Tabs and Tools|Other-Tabs-and-Tools]]). The **Tools** menu holds global settings.

## Collection (DAT) tab

### Paths (top)

| Field | Meaning |
|---|---|
| **Workspace (main folder)** | Optional. One folder with the subfolders `Emulatory`, `roms`, `bios`, `dat`, `to sort` — entering it fills in every path below. |
| **DAT folder** | Your `.dat` files (subfolders = groups/priority levels). |
| **ROM folder** | Root of the collection that ROM Helper builds and maintains. |
| **ToSort (unknown)** | Inbox for new files and destination for unknown ones. |

Next to each path is the **storage selector** (**Auto / 🌐 NAS/network / ⚡ SSD/NVMe / 💽 HDD**). It sets how many files are read in parallel during scans: several for NAS and SSD, one for HDD (parallel reads make a hard disk slower). *Auto* detects network drives.

### Main buttons

| Button | What it does | Changes files? |
|---|---|---|
| **📋 Load DATs** | Reads the DATs and shows the tree with ROM counts. Does not read the collection. Fast. | No |
| **🔍 Scan and report** | Scans the collection (only new/changed files are read) and shows per DAT and per game what is in place, what needs fixing and what is missing. | No* |
| **🔎 Find fixes** | Computes the complete fix plan from the index and shows it. | No |
| **🔧 Fix (apply)** | Executes the plan. Can be cancelled at any time and resumed later. | **Yes** |
| **🔧 Rebuild CHD from cue** | Rebuilds CHDs whose track layout does not match the DAT, using Redump cue sheets. | **Yes** |
| **🔄 Force full folder scan…** | Re-reads and re-hashes **every** file in a folder you choose (to detect silent corruption). Normally not needed. | No |
| **📄 Export lists…** | Writes three dated text files to `logs\`: complete games, games to fix, missing games. | No |

\* An unknown file that is too large to belong to a platform folder may be moved to ToSort during a scan, if ToSort is on the same drive. Files already known to the index are never moved by a scan.

### Fix options (next to the buttons)

These settings are remembered between sessions.

| Option | Effect |
|---|---|
| **fix level** | *Quick* — trusts CRC and size when extracting. *Normal (recommended)* — full SHA-1 validation, round-trip for CHD, files already in place are trusted. *Full / verify* — also re-verifies files already in place (slow). |
| **unknown → ToSort** | Files in the ROM tree that match no DAT are moved to ToSort. |
| **build incomplete games too** | Off (default): a game is only assembled when all its files are available. On: partial games are built too. |
| **delete ToSort files already in place** | A ToSort file whose identical, verified copy is already in its correct place is deleted as redundant. |
| **convert to target format** | Repacks games to the storage format from the DAT settings (ZIP / CHD / RVZ). Each conversion is verified and the source is deleted only after success. |
| **⚙ levels…** | Compression levels for CHD / ZIP / RVZ (same as *Tools → Compression*). |
| **confirmed copies → hardlinks** | Physical duplicates of confirmed files are replaced by hardlinks. The physical copy stays in the highest-priority folder. |
| **create hardlinks for child DATs** | Lower-priority DATs get hardlinks to the physical file instead of their own copy. |

The row with **create hardlinks for child DATs** also shows whether links can be created. The *🛡 Run as administrator* button and *run as administrator (auto)* option only matter for **symbolic** links across different drives. Hardlinks within one drive or share do not need them.

### DAT tree (left)

- Folders (numbered by priority, e.g. `📁 1. ROMS`) contain DATs. The colour shows the state of each DAT.
- **Tick / untick a DAT** to include or exclude it from scanning and fixing. The last report of an unticked DAT is kept.
- **Right-click a folder:**
  - **⬆ Higher / ⬇ Lower** (Ctrl+↑ / Ctrl+↓) — change the folder priority;
  - **⚙ Folder settings** — rules for all DATs in the folder;
  - **🔄 Force full scan of this folder**.
- **Right-click a DAT:**
  - **⚙ DAT settings…**, **⚙ Dependencies (parent/child)…**;
  - **🔄 Force full scan of this DAT's folder**;
  - **🖼 Generate icons for the whole DAT**.
- **Right-click several selected DATs → ⚙ Settings** lets you edit them in bulk.
- **Right-click the ToSort entry:**
  - *Add another ToSort folder…*, *Change main ToSort location…*, *Remove this folder from ToSort list*.

Below the tree, **⚙ DAT dependencies (parent/child)…** and **⚙ Selected DAT settings…** open the same dialogs as the right-click menu.

### Game list (right)

Shows the games of the selected DAT with their state. Above it:
- **Sort games:** alphabetically / size (descending);
- **Show:** all / ✅ complete only / 🔧 to-fix only / ⛔ missing only / ◐ incomplete;
- **Language:** filter by language tag (useful with translation sets).

**Right-click a game:**
- **🖼 Create icon** — pick box art for this game;
- **⬆ Update from a newer version…** — see [[Translations and Game Updates|Translations-and-Game-Updates]];
- **🌐 Replace with translation…**, **🌐 Replace file manually…**, **↩ Undo translation replacement**.

### Progress window

Long operations open a progress window with the overall progress, the current file and a live log. **⛔ Cancel** finishes the current game and stops. The final status is **Done**, **CANCELLED — progress saved, can resume**, or **ERROR — see log**. Every scan and fix also writes a full log file to `logs\`.

## Tools menu

| Entry | Purpose |
|---|---|
| **Global DAT settings (format / naming / rom_root)…** | Defaults for all DATs — see [[DAT Settings and Hierarchy|DAT-Settings-and-Hierarchy]]. |
| **Artwork API keys (SGDB / IGDB / TheGamesDB)…** | Optional keys for box-art sources (Libretro works without a key). |
| **RAM disk (temporary operations)…** | RAM disk size, drive letter and fallback temp folder — see [[Performance, NAS and RAM Disk|Performance-NAS-and-RAM-Disk]]. |
| **Compression (CHD / ZIP / RVZ)…** | Compression levels used by conversions. |
| **Language / Język…** | Polski / English (restart required). |
| **Classic CHD tool…** | The original single-file CHD tool (audit, convert, recompress, fix type) — see [[Other Tabs and Tools|Other-Tabs-and-Tools]]. |
