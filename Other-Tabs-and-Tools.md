# Other Tabs and Tools

## Index tab (advanced)

The index is the internal checksum database. **Normally you never touch this tab** — *Scan and report* on the Collection tab maintains the index for you. This tab is for scanning additional folders on demand:

- **➕ Add folder / ➖ Remove selected** — folders to index;
- **🔍 Incremental scan** — read new and changed files;
- **full re-scan (recompute checksums)** — hash everything again;
- **SHA-1 of CHD contents (chdman)** — also record the data checksum of each CHD;
- **👥 Show duplicates** — list identical files (same SHA-1 and size) across the indexed folders.

## Icons & shortcuts tab

Creates Windows icons and shortcuts for your games (for example, for use with a desktop dock or a launcher).

| Field / button | Meaning |
|---|---|
| **Games folder** | The folder with your games; with **subfolders = systems (RomRoot)** each subfolder is treated as one system. |
| **Emulators folder** | Where your emulators live (also used to find DolphinTool). |
| **Icons →** / **Shortcuts →** | Output folders. Empty = `\icons` and `\shortcuts` next to the games. |
| **🎮 Detect systems and emulators** | Fills the table **System (folder) → Emulator**. Pick a standalone emulator or a RetroArch core per system; the choice is saved. |
| **🖼 Create icons** | Multi-size `.ico` files from box art (Libretro Thumbnails; fallback SteamGridDB / IGDB / TheGamesDB if you set API keys). Existing icons are kept unless **overwrite existing** is on. |
| **🔗 Create .lnk shortcuts** | Shortcuts with the correct command line for each emulator (PCSX2, DuckStation, Dolphin, PPSSPP, Cemu, xemu, MAME, RetroArch cores…). Multi-disc games use the `.m3u` playlist where the emulator supports it, otherwise disc 1. |
| **🎵 Generate .m3u playlists** | Playlists for multi-disc games (UTF-8, LF — works with RetroArch and Batocera). |

For a single game: right-click it on the Collection tab → **🖼 Create icon** to choose among several artwork candidates. For a whole DAT: right-click the DAT → **🖼 Generate icons for the whole DAT**.

Artwork keys: *Tools → Artwork API keys…* — SteamGridDB key, IGDB Client ID + Secret (from dev.twitch.tv), TheGamesDB key. Empty = that source is disabled. Libretro needs no key.

## BIOS tab

- **BIOS folder (scan by MD5)** — point it at a folder with BIOS files. Files are identified by their MD5, so file names do not matter; ZIP/7z archives are searched too.
- **Emulators** — tick the emulators that should receive BIOS files. What each emulator needs, and where, is defined in `bios_manifest.json`.
- **📦 Scan and install to emulators** — copies the right files, under the right names, into each emulator's folder.
- **📥 Import System.dat** — extend the known BIOS list from libretro's `System.dat`.

## Updates tab

Updates your **emulator applications** from their official sources (GitHub releases, buildbot, the Dolphin website and others).

1. **🔎 Check versions** — fills the *Available* column and ticks emulators with a newer version.
2. **⬆ Update selected** — download and install the ticked ones.
3. **⟳ Force (selected)** — reinstall even if the version looks current.

Configuration files and saves are protected during an update, but a backup is still recommended. RetroArch **cores** are updated inside RetroArch (*Online Updater*); this tab updates the RetroArch application itself. Updates delivered as `.7z` need 7-Zip.

## Classic CHD tool

*Tools → Classic CHD tool…* — the original single-file tool, useful for loose CHD work outside the collection:

| Mode | What it does |
|---|---|
| **Audit (detect bad CHD)** | Finds suspicious CHDs, e.g. DVD games packed as CD. **🔧 Fix detected** retypes the flagged ones. |
| **Convert sources → CHD** | cue/gdi/iso/img/toc/nrg → CHD with the right command for CD or DVD. |
| **Recompress in place** | Recompress existing CHDs (useful with little free disk space). |
| **Fix type (DVD-as-CD)** | Rebuild CD-packed DVD images as proper DVD CHDs. |

Options: *verify after creation*, *low-disk mode*, *round-trip validation (when no DAT)*, *delete sources after successful conversion*. **🔍 Deep check (DAT)** tries several extraction methods on one CHD until the result matches a DAT. **⚙ Settings** holds the paths to **chdman** and **7-Zip**, the DAT folder, the compression preset and the number of threads.

## Command line (CLI)

Available when running from source or from the Linux package (`./cli.sh`). Run `chd-buddy <command> --help` for the options of each command.

| Command | Purpose |
|---|---|
| `info` | show CHD metadata |
| `audit` | audit a CHD collection |
| `fix` | recompress / retype CHDs |
| `convert` | cue/iso/img sources → CHD |
| `index` | incremental scan into the index |
| `dupes` | list duplicates from the index |
| `report` | collection state against the DAT tree |
| `rebuild` | fix the collection per the DATs (preview unless `--yes`) |
| `m3u` | generate playlists for multi-disc games |
| `icons` | create `.ico` icons |
| `shortcuts` | create `.lnk` shortcuts |
| `bios` | scan BIOS files by MD5, install or export them |
| `update` | update emulators |
| `mirror` | mirror a ROM tree to another location with links |

```bash
chd-buddy report  --dats D:\dats --roms Z:\ROMS
chd-buddy rebuild --dats D:\dats --roms Z:\ROMS --tosort Z:\ToSort          # preview
chd-buddy rebuild --dats D:\dats --roms Z:\ROMS --tosort Z:\ToSort --yes    # apply
```

The GUI is the primary, most complete interface. Some newer repair features are only available there.
