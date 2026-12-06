![GitHub license](https://img.shields.io/github/license/ipokampo/SwitchEmuModDownloader?style=for-the-badge)
![Build](https://img.shields.io/github/actions/workflow/status/ipokampo/SwitchEmuModDownloader/build.yml?branch=main&style=for-the-badge&label=build)

# Switch Emu Mod Downloader — maintained fork

This is a modified fork of [amakvana/SwitchEmuModDownloader](https://github.com/amakvana/SwitchEmuModDownloader)
(GPL-3.0), with changes made in 2026. The original is no longer maintained and its mod sources stopped working:
it created the per-game folders but left them empty because the download links were dead.

## What changed (v1.6.1)
- Official mods are read from the community mirror `yuzu-mirror/yuzu-mod-archive`.
- TheBoy181 mods (`theboy181/switch-ptchtxt-mods`) are downloaded as a single repo zip
  (no GitHub API, so no rate-limit crash) and cached next to the exe.
- Mods are always downloaded first and then installed per game version. Mods that don't
  match your game version are skipped and reported with the version they need.
- Existing mods are never overwritten.
- Errors are written to `SwitchEmuModDownloader.log` next to the exe.
- LexouilleTM source and the upstream update check were removed.

## Download
Windows x64 build: [Actions](https://github.com/ipokampo/SwitchEmuModDownloader/actions) → latest successful "Build Windows exe" run → artifact `SwitchEmuModDownloader-1.6.1-win-x64`
(you need to be signed in to GitHub to download artifacts).

## Notes
- If there is a `user` folder next to the exe, it is treated as a portable emulator folder.
  Run it from a folder without `user` to use your normal emulator data.
- Works with yuzu and forks that use the same `load` folder layout.
- All credit for the original program goes to [amakvana](https://github.com/amakvana).

---

## Original README

The text below is the original project's README. Download links, badges and donation links in it refer to the original project.

A Cross-Platform One-Click Games Mod Downloader for Switch emulators. Formerly known as YuzuModDownloader.

Perfect for those who need to download Switch emulation enhancement/workaround mods for their dumped games.

Compatible with both the standalone and installed versions of any Switch emulator.

![SwitchEmuModDownloaderAnimated](images/semd-1500.gif)

#### Did this program help you? Please consider buying me a cup of coffee to support my work

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/amakvana)
[![liberapay](https://liberapay.com/assets/widgets/donate.svg)](https://liberapay.com/amakvana/donate)

## Table of Contents

- [Overview](#overview)
  - [Methodology](#methodology)
  - [Usage](#usage)
- [Download](#downloads)
- [Installation](#installation)
  - [Windows](#windows)
  - [Linux](#linux)
  - [YouTube Tutorial](#installation---youtube-guide)
- [User Guide](https://github.com/amakvana/SwitchEmuModDownloader/blob/main/GUIDE.md)
- [Acknowledgements](#acknowledgements)

## Overview

### Methodology

1. Reads current games imported into your Switch emulator.
2. Reads selected `Download Server`
3. Scans game library to see available mods.
4. Fetches the mod URL's for current games.
5. Downloads & extracts it into the emulators' Mod folder.

### Usage

See [GUIDE](https://github.com/amakvana/SwitchEmuModDownloader/blob/main/GUIDE.md)

https://github.com/amakvana/SwitchEmuModDownloader/blob/main/GUIDE.md

## Downloads

https://github.com/amakvana/SwitchEmuModDownloader/releases/latest

Requires:

- Latest [7-Zip](https://www.7-zip.org/a/7z2301-x64.msi) installed.
- Latest .NET 8 Desktop Runtime for [Windows](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.1-windows-x64-installer) or [Linux](https://learn.microsoft.com/en-gb/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website) installed.
- Latest [Edge Chromium](https://www.microsoft.com/en-us/edge/download) or [Google Chrome](https://www.google.com/chrome/) installed. Linux - deb only.
- Latest [Visual C++ X64 Redistributable](https://aka.ms/vs/16/release/vc_redist.x64.exe) installed.
- Latest Switch emulator configured & gamepaths set.

## Installation

SwitchEmuModDownloader does not require Administrator privileges to run.

Refer to the [GUIDE](https://github.com/amakvana/SwitchEmuModDownloader/blob/main/GUIDE.md) for usage instructions.

### Windows

Extract the entire contents of the `SwitchEmuModDownloader-X.X.X.X-Windows-x64.zip` file and place it into the same folder your emulator's executable resides.

![SwitchEmuModDownloaderSetupWindowsAnimated](images/semd-setup-windows.gif)

### Linux

Extract the entire contents of the `SwitchEmuModDownloader-X.X.X.X-Linux-x64.zip` file onto your desktop then run the following commands within Terminal:

```
cd ~/Desktop
chmod +x SwitchEmuModDownloader
./SwitchEmuModDownloader
```

You can double click on SwitchEmuModDownloader to execute it, once the first two commands above have been ran (3rd is to run it from Terminal).

![SwitchEmuModDownloaderSetupLinuxAnimated](images/semd-setup-linux.gif)

## Installation - YouTube Guide

[![Watch the video](images/semd-youtube.jpg)](https://youtu.be/q_2ivWN07Kw)

## Acknowledgements

Special thanks to the following:

- [Former Citrus Fruit-Named Emulator Team](https://web.archive.org/web/20230303133913/https://yuzu-emu.org/) - Former Nintendo Switch Emulator Developers
- [TheBoy181](https://github.com/theboy181/) - [Alternative Mods Download Mirror](https://github.com/theboy181/switch-ptchtxt-mods)
- [HolographicWings](https://github.com/HolographicWings) - [Alternative Mods Download Mirror](https://github.com/HolographicWings/TOTK-Mods-collection)
- [LexouilleTM](https://github.com/LexouilleTM) - [Switch-Mods Wiki Alternative Mods Download Mirror](https://github.com/LexouilleTM/yuzu-mods-archive)
- [Agus Raharjo](https://www.iconfinder.com/agusraharj) - Icons
- [Mr. Sujano](https://www.youtube.com/watch?v=q_2ivWN07Kw) - YouTube Installation Guide
