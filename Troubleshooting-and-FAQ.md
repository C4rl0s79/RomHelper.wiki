# Troubleshooting and FAQ

### "No working chdman found"
chdman is missing, or your antivirus removed or zeroed it. Put `chdman.exe` next to `ROM Helper.exe` or in PATH, or set its path in *Tools → Classic CHD tool… → ⚙ Settings*. Add antivirus exclusions for `chdman.exe` and your ROM folder. See [Required programs](Home#required-programs).

### My disc games in CHD show as missing
chdman was not available when they were scanned. Fix chdman (above), then use **🔄 Force full scan** on that DAT's folder (right-click the DAT) so the CHDs are identified.

### GameCube / Wii games are not converted to RVZ
DolphinTool was not found. It is searched for in the **emulators folder** (`<emulators>\Dolphin\DolphinTool.exe` or below). Set the emulators folder on the *Icons & shortcuts* tab or via the workspace folder.

### The first scan takes very long
The first scan reads every file once. On a NAS over the internet this can take hours. Cancel whenever you need to; progress is kept and the next scan continues. Later scans only read new or changed files. Set the correct **storage type** (NAS/SSD/HDD) next to each path.

### Do I have to scan before every fix?
No. *Find fixes* and *Fix* work from the index, also right after restarting the program. Scan again only when files were added or changed **outside** ROM Helper (e.g. new files dropped into ToSort).

### I cancelled a fix — is my collection broken?
No. Cancelling finishes the current game and stops. Every completed step is recorded. Click **Fix (apply)** again and it continues where it stopped.

### The preview wants to move lots of files to ToSort
Do not apply it. Check what changed: folder naming (DAT names vs EmulationStation), target folders, ticked DATs, the folder order. If the rules file `_reguly.json` in the DAT folder cannot be read, ROM Helper uses its `.bak`, or stops with an error — it never continues with default rules.

### Links are not created / child DAT folders stay empty
Hardlinks only work **within the same drive or network share**. Keep the whole ROM folder on one volume. If a lower-priority DAT's folder is on a different drive, the link cannot be made and nothing is copied. Administrator rights are not needed for hardlinks.

### Why are some games still physical copies in two places?
- The two copies are on **different drives or shares** — hardlinks only work within one volume.
- The lower folder has **always physical copies** set.
- The copies were made before linking was enabled. Tick **confirmed copies → hardlinks** and run a fix.

### Emulator says "Failed to inflate" for a ZIP
The ZIP uses a compression method the emulator cannot read (e.g. ZSTD). ROM Helper marks such ZIPs as *to fix*, and the next fix repacks them in place as TorrentZip (Deflate) in stage 2.

### A PS2 (or other) game shows 🧩
Its CHD has the correct data but the wrong container type (e.g. a DVD game packed as CD). The fix (stage 2) rebuilds it; *Find fixes* lists it as a rebuild.

### The fix wants to repack many ZIPs I already had
Since version 0.6.95 every ZIP is stored as a **TorrentZip** (byte-identical to RomVault). ZIPs from other tools are repacked once, in stage 2 of the fix. After that, identical ZIPs in different sets can share one file.

### A lone .bin has no .cue
Put Redump cue-sheet packs (zipped is fine) into `ToSort\cues`. Fixes copy the matching cue sheet from there, and the library itself is never touched.

### Some games are "incomplete" (◐)
Some files of those games are missing everywhere. By default, incomplete games are not built, so shared tracks don't clutter many sets. Tick **build incomplete games too** if you want them anyway.

### The window says "Not responding"
Should not happen in current versions — long operations run in the background and show progress with the current file name. If it does, wait a moment. If it persists, send the latest file from `logs\` and `chd_buddy_crash.log` with your bug report.

### The interface is partly in Polish
Switch to English via *Tools → Language / Język…* and restart. A few newer entries are not translated yet; this guide describes them in English.

### Reporting a problem
Open an [issue](https://github.com/C4rl0s79/RomHelper/issues) and attach:
- the ROM Helper version (from the release you downloaded);
- the relevant log from `logs\`;
- `chd_buddy_crash.log` if it exists;
- what you expected, and what happened instead.
