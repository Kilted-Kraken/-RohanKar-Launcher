# RohanKar Launcher

A desktop game launcher for the classic PC game collection uploaded to [Archive.org](https://archive.org/search?query=uploader%3Arohanjackson071%40gmail.com) by **rohanjackson071**. Browse, install, and launch games from a single polished interface — no account required.

<img width="1280" height="800" alt="Screenshot 2026-03-23 221326" src="https://github.com/user-attachments/assets/bd3b0e92-6f0f-4d99-9138-b4e0deae2155" />

---

## Features

### 🎮 Game Library
- Pulls the full game catalogue directly from Archive.org
- Search by title and sort by name, date archived, date published, or developer
- Installed games shown with a badge
- Option to show installed games first in the list

### 📦 Download & Install
- One-click download and automatic extraction (ZIP, 7z, RAR supported)
- Removes Windows download blocks and grants launch permission to native Linux executables
- Optionally deletes the archive after installation to save space
- Configurable download and install folder locations

### 🚀 Launching
- Automatically finds and launches the correct executable
- Smart exe picker for games with multiple launch options (e.g. DOSBox vs native)
- On Linux, launches Windows games with Faugus Launcher (preferred) or Wine
- Set a default executable so future launches skip the picker
- Playtime tracking per game

### 🖼️ Game Detail Panel
- Hero banner image — pulled automatically from a `hero.png` bundled in the game's archive
- Archive.org description, year, download count, and file size
- Readme viewer (reads the readme packaged with the game)
- Archive.org user reviews tab
- Open the install folder directly in the system file manager

### 🔔 Updates
- Packaged Windows builds check for new releases on launch
- Linux update checks are disabled until official Linux release artifacts are available

### 🎮 Gamepad / Controller Support

- Full gamepad navigation with standard W3C layout (Xbox / PS controllers)
- Browse the game library, navigate menus, launch and install games entirely with a controller
- On-screen keyboard for text input (search, notes)
- Mouse mode via L3 toggle
- Contextual hint bar showing available controls

### 🎮 Add to Steam

- Add any installed game to your Steam library as a Non-Steam shortcut directly from the launcher
- Exe picker modal for games with multiple executables
- Writes correctly-formatted shortcuts.vdf matching Steam's own format
- Linux shortcuts use Faugus Launcher or Wine to start Windows games

---

## Installation

### Windows

1. Go to the [latest release](https://github.com/Kilted-Kraken/-RohanKar-Launcher/releases/latest)
2. Download **RohanKar Launcher Setup x.x.x.exe**
3. Run the installer

> **Note:** Windows may show a SmartScreen warning on first run. Click **More info → Run anyway**. This is expected for unsigned installers from new publishers.

> **Upgrading from v1.0.8 or earlier?** The auto-updater in older versions does not work correctly. Please download and install **v1.0.9** manually from the link above. From v1.0.9 onwards, updates will be detected and linked to automatically.

### Linux

Linux support is currently available by building the AppImage from source. Until an AppImage is attached to an official GitHub release, there is no supported prebuilt Linux download.

#### Fedora prerequisites

```bash
sudo dnf install nodejs npm 7zip
```

Install [Faugus Launcher](https://github.com/Faugus/faugus-launcher) to run Windows games. The native Fedora package is preferred:

```bash
sudo dnf copr enable faugus/faugus-launcher
sudo dnf install faugus-launcher
```

Faugus can alternatively be installed from Flathub:

```bash
flatpak install flathub io.github.Faugus.faugus-launcher
```

Wine is supported as a fallback when Faugus Launcher is unavailable.

#### Build and run

```bash
git clone https://github.com/Kilted-Kraken/-RohanKar-Launcher.git RohanKar-Launcher
cd RohanKar-Launcher
npm install
npm run build -- --linux appimage
chmod +x dist/*.AppImage
./dist/RohanKar\ Launcher-*.AppImage
```

The completed AppImage is written to `dist/`. AppImage builds are portable and can be moved to a folder such as `~/Applications`.

#### Linux behavior

- Windows `.exe` files launch through native Faugus Launcher, Flatpak Faugus Launcher, or Wine in that order.
- Native Linux scripts, AppImages, `.run` files, and executable binaries are discovered by the executable picker.
- ZIP archives have a bundled extraction fallback; 7z and RAR archives require the system `7z` or `7zz` command.
- Open-folder actions use the system file manager through `xdg-open`.
- Add to Steam supports native Linux Steam locations and uses Faugus Launcher or Wine for Windows games.
- Restart Steam after adding a shortcut so it appears in the library.

#### Linux troubleshooting

- If the AppImage is not executable, run `chmod +x dist/*.AppImage`.
- If FUSE is unavailable, run the AppImage with `--appimage-extract-and-run` or install Fedora's `fuse-libs` package.
- If a Windows game reports that no runner is available, verify Faugus with `flatpak list | grep Faugus` or `command -v faugus-launcher`.
- If 7z or RAR extraction fails, verify 7-Zip with `command -v 7z`.
- Flatpak Faugus can access games stored under the user's home directory. Custom locations may require an additional Flatpak filesystem permission.

> **Development note:** Linux/AppImage and Faugus Launcher support in this fork was developed with assistance from OpenCode AI and tested on Fedora Linux 44.

---

## Requirements

- Internet connection (to browse and download games from Archive.org)
- Windows 10 or later for the Windows build
- A modern x86_64 Linux distribution for the AppImage build
- Faugus Launcher or Wine to run Windows games on Linux
- 7-Zip (`7z` or `7zz`) for 7z and RAR archives on Linux
- Node.js and npm when building the Linux AppImage from source

---

## Notes for Game Uploaders

To include a hero banner image for your game, place a file named `hero.png` in the root of your archive alongside the game folder and readme. The launcher will automatically display it as the banner when your game is selected.

Recommended hero image dimensions: **1920 × 620px**

---

## Tech Stack

- [Electron](https://www.electronjs.org/)
- [better-sqlite3](https://github.com/WiseLibs/better-sqlite3)
- [electron-updater](https://www.electron.build/auto-update)
- [Archive.org Advancedsearch API](https://archive.org/advancedsearch.php)

---

## License

This project is not affiliated with the Internet Archive. All games in the collection are property of their respective owners and are hosted publicly on Archive.org.
