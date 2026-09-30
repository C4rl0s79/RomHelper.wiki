# Scanning and Fixing

The everyday cycle is **🔍 Scan and report → 🔎 Find fixes → 🔧 Fix (apply)**.

## 🔍 Scan and report

**What is scanned:** the folders of the **ticked DATs**, plus all ToSort folders. Both folder-name styles are checked (full DAT names and EmulationStation names), so files in an older layout are still found. The DAT selected in the tree is scanned first.

**What is read:**
- **new or changed files only.** A file already in the index with the same size and date is not read again;
- **ZIP / 7z archives** are indexed member by member (with SHA-1), so a game inside an archive is recognized without extracting it permanently;
- **CHD files:** the checksum of the disc data is taken from the CHD header, which is enough for most games. When the DAT describes a disc as separate tracks (bin/cue), ROM Helper identifies the CHD by extracting it once, **only against disc DATs**, and stores the result — it is never repeated for the same file;
- **size cap:** a loose file larger than the largest ROM in the DATs of its folder cannot be any of them and is not read. Archives and ToSort are exempt.

**Speed:** folders are listed and files read in parallel according to the storage selector (NAS/SSD several at once, HDD one). The first scan of a large collection on a NAS can take hours; later scans take minutes.

**Cancelling a scan:** stops immediately. Everything read so far is kept, the results collected so far are matched and shown, and the next scan continues instead of starting over.

**After the scan** each DAT shows its counts and colour, and the game list shows the state of every game (see [[Core Concepts|Core-Concepts]]).

## 🔎 Find fixes (preview)

Computes the full plan **from the index** and changes nothing. The progress window and the log list every planned operation, for example:
- **link** — a hardlink for a lower-priority DAT;
- **move / rename** — a file in the wrong place or with the wrong name;
- **extract / repack** — a game inside an archive, or a ZIP with the wrong compression method;
- **convert** — to CHD / ZIP / RVZ (only with *convert to target format*);
- **rebuild** — a CHD with the wrong container (🧩);
- **delete** — a redundant ToSort copy (only with *delete ToSort files already in place*);
- **→ ToSort** — unknown files (only with *unknown → ToSort*).

If the plan looks right, click **🔧 Fix (apply)**.

> **Read the preview after changing settings.** If the preview suddenly wants to move thousands of files to ToSort, a setting is probably wrong (e.g. folder names, target folder) — fix the setting instead of applying. ROM Helper stops with an error rather than guessing if its rules file (`_reguly.json`) cannot be read.

## 🔧 Fix (apply)

Executes the plan from the index. **It does not rescan.** You can open the program and go straight to *Fix*, as long as nothing was changed on disk outside ROM Helper.

The fix runs in **two stages** so the quick results arrive early:

1. **Stage 1 — fast operations in all folders:** hardlinks, moves, renames. After this stage, all your DAT sets are as complete as the files allow.
2. **Stage 2 — slow operations:** conversions to CHD / ZIP / RVZ and CHD rebuilds. Over a NAS these transfer data, so they can take a long time.

Then a **cleanup** runs:
- redundant ToSort copies are removed (if enabled);
- `.cue` sheets left behind by a CHD conversion, and cue files whose tracks no longer exist, are deleted;
- empty folders are removed.

**Safety during a fix:**
- files are extracted with SHA-1 validation. A CHD must survive a round trip, and an RVZ must pass DolphinTool verify, before anything is replaced;
- sources are deleted only after the new file is verified. For multi-disc games, only at the end of the whole fix;
- nothing is overwritten. A name collision is reported, not resolved by deleting.

**Cancelling a fix:** **⛔ Cancel** lets the current game finish (all games in flight, during conversions), then stops. Every completed operation is recorded in the index right away. The next **Fix** continues where it stopped, and games already done are not rebuilt.

**Counts after a fix** are recomputed from the index — also after a cancelled fix. You do not need to scan again to see the new state.

**Missing base folders:** if a target folder (rom_root) does not exist, ROM Helper asks before creating it. Answer *No* if it is a typo in the settings.

## 🔧 Rebuild CHD from cue

For disc games stored as CHD, ROM Helper can rebuild CHDs whose **track layout** does not match the DAT (for example several tracks glued into one because the CHD was made from a wrong or missing cue sheet).

1. Put **Redump cue sheet packs** into `<DAT folder>\cues\` (they can stay zipped).
2. Click **🔧 Rebuild CHD from cue**.
3. For each affected game the tracks are extracted and verified by SHA-1 against the DAT, a new CHD is created with the correct cue (`createcd`) and checked by round-trip. The old file is replaced only after that succeeds.

CHDs with the wrong **container type** (🧩, e.g. a DVD game packed as CD) are rebuilt by the normal fix (stage 2) and appear in *Find fixes*.

## 🔄 Force full folder scan

Re-reads and re-hashes every file in a folder, including files the index already knows. Use it when you suspect silent corruption or files changed without their date changing. It does not change files, only the index, and it can be cancelled. Also available per folder and per DAT from the right-click menu.

## 📄 Export lists

Writes three text files with a timestamp to `logs\` next to the exe: complete games (`have_…`), games to fix (`do_naprawy_…`) and missing games (`brak_…`). Each line reads `DAT :: game`, then the state and path. Run a scan or *Find fixes* first.
