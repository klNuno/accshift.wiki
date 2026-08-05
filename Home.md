# accshift Wiki

accshift is a desktop app that lets you switch between accounts on game launchers (Steam, Riot, Battle.net, Epic Games, Ubisoft Connect, Roblox, GOG Galaxy, Jagex Launcher, Discord) in one click, without typing your password every time. It runs locally on your PC and does not ask for launcher passwords; Roblox also supports explicitly pasting its login cookie.

This wiki documents the current `1.0.x` releases. Where a page and the app
disagree, the app is right and the page is a bug worth reporting.

The interface ships in seven languages: English, Spanish, French, Portuguese,
Brazilian Portuguese, Russian and Simplified Chinese.

Windows is the primary target. macOS supports Steam and Battle.net, Linux supports Steam; the other launchers are Windows-only because they have no usable client on those operating systems.

## Install

- **Windows**: `winget install klNuno.Accshift`, or the NSIS or MSI installer
  from [Releases](https://github.com/klNuno/accshift/releases).
- **Linux**: deb, rpm or AppImage from Releases.
- **macOS**: dmg from Releases. The build is unsigned for now, so run
  `xattr -cr /Applications/Accshift.app` once if Gatekeeper complains.

Windows keeps itself up to date in the background, see [Updates](Updates).

## First launch

The first time you open accshift, a short tour walks you through the basics
(adding accounts, switching, settings), then asks whether you want to share the
enhanced usage statistics. That screen has two answers, and the one that
declines leaves the anonymous counters on. Nothing is sent before you answer,
and everything, counters included, can be switched off afterwards in
Settings > Privacy. See [Anonymous analytics](Telemetry).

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

| Feature         | Windows | macOS | Linux                       |
| --------------- | ------- | ----- | --------------------------- |
| Steam           | Yes     | Yes   | Yes (native, Flatpak, Snap) |
| Riot Games      | Yes     | No    | No                          |
| Battle.net      | Yes     | Yes   | No                          |
| Epic Games      | Yes     | No    | No                          |
| Ubisoft Connect | Yes     | No    | No                          |
| Roblox          | Yes     | No    | No                          |
| GOG Galaxy      | Preview | No    | No                          |
| Jagex Launcher  | Preview | No    | No                          |
| Discord         | Preview | No    | No                          |
| CLI             | Yes     | Yes   | Yes                         |

Run `accshift platforms` to see which platforms the current build can actually drive on your machine.

`Preview` means the GUI and CLI are implemented and mechanically tested on
Windows, but the complete sign-in flow still needs broader testing with real
accounts.
