# Installation

## Requirements

- Python 3.11
- Node.js LTS
- ffmpeg
- espeak-ng (required for Kokoro engine)

## Recommended (mise)

[mise](https://mise.jdx.dev) manages all tool versions and project tasks.

```bash
git clone https://github.com/pietro1704/Epub-to-Mp3.git
cd Epub-to-Mp3
mise run install
```

This sets up: Python 3.11 venv, pip dependencies, npm, and the Piper binary.

## Manual

```bash
pip install -r requirements.txt
brew install ffmpeg espeak-ng   # macOS
# sudo apt install ffmpeg espeak-ng  # Linux
```

## Desktop App

Pre-built binaries are published on every commit to master:

| Platform | Install |
|----------|---------|
| macOS (Apple Silicon) | `.dmg` from [Releases](https://github.com/pietro1704/Epub-to-Mp3/releases) or `brew install --cask epub-to-mp3` |
| Windows (x64) | `*_x64-setup.exe` or `*.msi` from [Releases](https://github.com/pietro1704/Epub-to-Mp3/releases) |
| Linux (Flatpak) | `*.flatpak` — `flatpak install Epub.to.Mp3_x86_64.flatpak` |
| Linux (Snap) | `*.snap` — `snap install --dangerous Epub.to.Mp3_x86_64.snap` |
| Linux (AppImage / deb) | from [Releases](https://github.com/pietro1704/Epub-to-Mp3/releases) |
| Linux (AUR) | `yay -S epub-to-mp3-bin` |
| Android | `EpubToMp3_android.apk` from [Releases](https://github.com/pietro1704/Epub-to-Mp3/releases) |
| iOS (sideload) | `EpubToMp3_ios.ipa` via AltStore or Sideloadly |
| Docker | `docker pull ghcr.io/pietro1704/epub-to-mp3:latest` |

## Docker

```bash
docker run -p 7860:7860 ghcr.io/pietro1704/epub-to-mp3:latest
```

Output files are stored in `/data/epub-to-mp3/output/` inside the container. Mount a volume to persist them:

```bash
docker run -p 7860:7860 -v /local/path:/data/epub-to-mp3 ghcr.io/pietro1704/epub-to-mp3:latest
```
