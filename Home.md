# accshift Wiki

accshift is a desktop app that lets you switch between accounts on game launchers (Steam, Riot, Battle.net, Epic Games, Ubisoft Connect, Roblox, GOG Galaxy, Jagex Launcher, Discord) in one click, without typing your password every time. It runs locally on your PC and does not ask for launcher passwords; Roblox also supports explicitly pasting its login cookie.

This wiki documents the upcoming `1.0.0` code. The latest stable installer is
still `0.9.0`, so some pages describe features that have not reached a stable
release yet.

Windows is the primary target. macOS supports Steam and Battle.net, Linux supports Steam; the other launchers are Windows-only because they have no usable client on those operating systems.

## First launch

The first time you open accshift, a short tour walks you through the basics
(adding accounts, switching, settings) and asks whether you want to share the
enhanced usage stats. Anonymous counters run once that screen is done, and
Settings > Privacy turns everything off in one click, at any time.

## Pages

### Platforms

- [Steam](Steam): Windows, Linux, macOS
- [Riot Games](Riot-Games): Windows
- [Battle.net](Battle.net): Windows, macOS
- [Epic Games](Epic-Games): Windows
- [Ubisoft Connect](Ubisoft-Connect): Windows
- [Roblox](Roblox): Windows
- [GOG Galaxy](GOG-Galaxy): Windows
- [Jagex Launcher](Jagex-Launcher): Windows
- [Discord](Discord): Windows

### Per-OS notes

- [Linux](Linux): native, Flatpak and Snap Steam
- [macOS](macOS): Steam and Battle.net

### Reference

- [CLI](CLI): `accshift` command-line binary
- [Integrations](Integrations): deep links, CLI, Stream Deck and scripts
- [Settings](Settings): every tab and toggle
- [CS2 Stats Bridge](CS2-Bridge): optional external endpoint contract
- [Security & Data](Security): storage paths, encryption per OS, PIN lock
- [Anonymous analytics](Telemetry): fields, switches, retention, export and deletion
- [Privacy Policy](Privacy-Policy): legal basis and data-subject rights
- [Updates](Updates): signed Windows updates
- [Troubleshooting](Troubleshooting): common errors and fixes

## At a glance

| Feature         | Windows | macOS           | Linux                              |
| --------------- | ------- | --------------- | ---------------------------------- |
| Steam           | Yes     | Yes             | Yes (native, Flatpak, Snap)        |
| Riot Games      | Yes     | No              | No                                 |
| Battle.net      | Yes     | Yes             | No                                 |
| Epic Games      | Yes     | No              | No                                 |
| Ubisoft Connect | Yes     | No              | No                                 |
| Roblox          | Yes     | No              | No                                 |
| GOG Galaxy      | Preview | No              | No                                 |
| Jagex Launcher  | Preview | No              | No                                 |
| Discord         | Preview | No              | No                                 |
| CLI             | Yes     | Yes             | Yes                                |

Run `accshift platforms` to see which platforms the current build can actually drive on your machine.

`Preview` means the GUI and CLI are implemented and mechanically tested on
Windows, but the complete sign-in flow still needs broader testing with real
accounts.
