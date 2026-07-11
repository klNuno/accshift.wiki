# accshift Wiki

accshift is a desktop app that lets you switch between accounts on game launchers (Steam, Riot, Battle.net, Epic Games, Ubisoft Connect, Roblox, GOG Galaxy, Jagex Launcher, Discord) in one click, without typing your password every time. It runs locally on your PC and never asks for your credentials.

Windows is the primary target. Linux and macOS support Steam; the other launchers are Windows-only because they have no usable client on those operating systems.

## First launch

The first time you open accshift, a short tour walks you through the basics (adding accounts, switching, settings) and asks whether you want to share anonymous usage data. You can change every choice later in Settings > Privacy.

## Pages

### Platforms

- [Steam](Steam): Windows, Linux, macOS
- [Riot Games](Riot-Games): Windows
- [Battle.net](Battle.net): Windows
- [Epic Games](Epic-Games): Windows
- [Ubisoft Connect](Ubisoft-Connect): Windows
- [Roblox](Roblox): Windows
- [GOG Galaxy](GOG-Galaxy): Windows
- [Jagex Launcher](Jagex-Launcher): Windows
- [Discord](Discord): Windows

### Per-OS notes

- [Linux](Linux): native and Flatpak Steam
- [macOS](macOS): Steam via the App Support layout

### Reference

- [CLI](CLI): `accshift` command-line binary
- [Settings](Settings): every tab and toggle
- [Security & Data](Security): storage paths, encryption per OS, PIN lock
- [Telemetry](Telemetry): what is collected, two-mode opt-in, log upload
- [Updates](Updates): auto-updates via the Tauri updater
- [Troubleshooting](Troubleshooting): common errors and fixes

## At a glance

| Feature         | Windows | macOS           | Linux                              |
| --------------- | ------- | --------------- | ---------------------------------- |
| Steam           | Yes     | Yes (GUI ready) | Yes (GUI ready, Flatpak supported) |
| Riot Games      | Yes     | No              | No                                 |
| Battle.net      | Yes     | No              | No                                 |
| Epic Games      | Yes     | No              | No                                 |
| Ubisoft Connect | Yes     | No              | No                                 |
| Roblox          | Yes     | No              | No                                 |
| GOG Galaxy      | Yes     | No              | No                                 |
| Jagex Launcher  | Yes     | No              | No                                 |
| Discord         | Yes     | No              | No                                 |
| CLI             | Yes     | Yes             | Yes                                |

Run `accshift platforms` to see which platforms the current build can actually drive on your machine.
