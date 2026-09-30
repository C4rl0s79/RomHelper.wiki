# Installation

> First read **[Required programs](Home#required-programs)** on the Home page — ROM Helper needs **chdman** for any disc system and **DolphinTool** for GameCube/Wii RVZ.

## Windows (recommended)

1. Download **`ROM Helper.exe`** from the [Releases](https://github.com/C4rl0s79/RomHelper/releases) page.
2. Put it in **its own folder**, e.g. `D:\Rom Helper\`. The program is portable: settings, the checksum index, caches and logs are written **next to the exe** (see [[Files and Settings|Files-and-Settings]]). Do not put it inside your ROM folder.
3. Copy **`chdman.exe`** next to `ROM Helper.exe` (or add it to PATH, or set its path in *Tools → Classic CHD tool… → ⚙ Settings*).
4. For GameCube/Wii: make sure Dolphin (with `DolphinTool.exe`) is inside the emulators folder you will set in ROM Helper.
5. Optional: install **ImDisk Toolkit** (RAM disk) and **7-Zip**.
6. Start `ROM Helper.exe`. Switch the language via *Tools → Language / Język…* → **English** and restart.

No installer, no Python and no administrator rights are needed.

### Checking that the tools are found

- **chdman:** open *Tools → Classic CHD tool…*. If chdman is missing, the tool says *"No working chdman"* and asks for the path in *⚙ Settings*.
- **ImDisk:** *Tools → RAM disk (temporary operations)…* shows **"ImDisk detected"** or **"ImDisk NOT detected"**.
- **DolphinTool:** it is looked up in the emulators folder when a conversion to RVZ starts; the log says so if it is not found.

## Linux (source package)

Each release also has **`chd_buddy-<version>-linux.zip`** — the Python sources with install scripts. There is no Linux binary.

1. Install the system packages for your distribution (these include **chdman** via `mame-tools`):

| Distribution | Command |
|---|---|
| Debian / Ubuntu / Mint / Pop!_OS | `sudo apt install -y python3 python3-venv python3-pip mame-tools p7zip-full libxcb-cursor0 libxcb-xinerama0 libxkbcommon-x11-0 libegl1` |
| Fedora / RHEL / Nobara | `sudo dnf install -y python3 python3-pip mame-tools p7zip xcb-util-cursor libxkbcommon-x11 mesa-libEGL` |
| Arch / Manjaro / EndeavourOS | `sudo pacman -S --needed python python-pip mame-tools p7zip xcb-util-cursor libxkbcommon-x11` |
| openSUSE | `sudo zypper install python311 python311-pip mame-tools p7zip-full xcb-util-cursor libxkbcommon-x11-0` |

2. Unpack and install:

```bash
unzip chd_buddy-<version>-linux.zip
cd chd_buddy-<version>
./install.sh      # creates a local .venv and installs the Python packages
./run.sh          # start the GUI
./cli.sh --help   # command-line interface
```

Requirements: **Python 3.11+** with `venv`. Without the Qt system libraries only `./cli.sh` works. The RAM-disk feature is Windows-only.

## From source (any OS)

```bash
pip install -e .[gui,archives,icons]   # GUI + .7z support + icon generation
chd-buddy-suite                        # start the main program
chd-buddy --help                       # command-line interface
```
