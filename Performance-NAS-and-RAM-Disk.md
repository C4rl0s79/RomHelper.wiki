# Performance, NAS and RAM Disk

## Storage selector (per folder)

Every path on the Collection tab has a selector: **Auto / 🌐 NAS/network / ⚡ SSD/NVMe / 💽 HDD**.

| Setting | Behaviour |
|---|---|
| **NAS/network** | Many folders listed and several files read at once — hides network latency. |
| **SSD/NVMe** | Several files read at once. |
| **HDD** | One file at a time. Parallel reads make a spinning disk seek constantly and slow it down. |
| **Auto** | Network drives are detected as NAS; local drives are treated as SSD. |

Set **HDD** explicitly for folders on mechanical drives.

## Working with a NAS

ROM Helper is designed for collections on a NAS, including a NAS reached **over the internet** (e.g. via a VPN such as Tailscale), where every request has noticeable latency:

- **After the first scan, planning stays local.** *Find fixes* and the planning part of *Fix* use the index on your PC; they do not ask the NAS about every file.
- **Downloads** from the NAS use several parallel reads per file. That gives several times the speed of a single stream on a high-latency link.
- **Uploads** to the NAS use a single sequential stream. Parallel writes to a remote NTFS/SMB share turned out to be dramatically slower.
- **Conversions overlap:** while one game is being converted, the next one is downloaded and the previous one uploaded.
- **Network drops and sleep:** if the NAS becomes unavailable during a long operation (Wi-Fi drop, laptop waking up), ROM Helper waits for it to come back and continues on its own. It does not mark files as missing or abort.
- **Temporary files never go to the NAS.**

## RAM disk

*Tools → RAM disk (temporary operations)…*

Extracting, identifying and rebuilding CHDs needs a lot of temporary space — a DVD image can be 8 GB. With a RAM disk this happens in memory: faster, and nothing is left on your disks if the program is interrupted.

| Option | Meaning |
|---|---|
| **Use RAM disk (ImDisk) for extract/repack** | On/off. Requires **ImDisk** (see [Required programs](Home#required-programs)). The dialog shows *ImDisk detected* / *ImDisk NOT detected*. |
| **Size** | RAM disk size in GB (default 40). It should fit your largest disc image (plus its extracted form) and still leave enough memory for Windows. |
| **Drive letter** | Default `R:`. |
| **Temp folder (fallback)** | Where temporary files go when the RAM disk is off or too small for a particular game. Empty = the local disk with the most free space is chosen automatically. |

The RAM disk is created and **formatted automatically** when the program starts. Creating it shows **one UAC prompt**, because ImDisk needs administrator rights; the rest of the program keeps running without them. The RAM disk is removed when the program closes. Games that do not fit are processed in the fallback folder, and the program reserves memory before starting each download so it does not run out mid-way.

## Compression levels

*Tools → Compression (CHD / ZIP / RVZ)…* or the **⚙ levels…** button next to *convert to target format*:

| Format | Setting | Default |
|---|---|---|
| **CHD** | preset: *default* (chdman decides), *max* (smallest, slower), *fast*, *none* | default |
| **ZIP** | Deflate level 0–9 | 6 |
| **RVZ** | zstd level 1–22 and block size | 5, 128 KB |

Changes apply from the next conversion. Existing files are not recompressed.

**ZIPs are written as TorrentZip.** ROM Helper writes every ZIP with Deflate in the **TorrentZip** layout, byte-identical to RomVault/TrrntZip. Every emulator can read it, and identical content always gives an identical file, which is what makes hardlink deduplication of ZIPs possible. For exact compatibility, ROM Helper ships the classic zlib library (`chd_zlib1.dll`) inside the exe.

During the scan, ZIPs that use an incompatible method (e.g. ZSTD, which many emulators reject with *"Failed to inflate"*) or that are not TorrentZips are marked *to fix*. The fix repacks them in place in **stage 2**, and hardlinks to them are kept. ZIPs whose checksum is itself listed in a DAT (dir2dat-style sets) are left untouched.

**RVZ** uses the compression settings stated in the DAT's name when it has them (e.g. `zstd-19-128k`), so the files match that DAT bit for bit.

## Tips

- Run the **first scan** at a time when it can take long. After that, scans only read new files.
- **Tick only the DATs you work on.** Scans cover only the folders of ticked DATs. The last report of an unticked DAT stays visible.
- Keep the **ROM folder on one volume/share** so duplicates can be hardlinks instead of copies.
- A long operation always shows progress with the current file name. If it appears stuck, look at the last lines of the log in the progress window.
