# Troubleshooting

<p align="center"><img src="https://pichostttt.top/americas-launcher-gta6-3.jpg" width="900" alt="Americas Launcher — Settings"></p>

## The game stops with "The update changed larp_runtime.dll"

LMB's setup runs again on the next launch after an update. In **v3.6.2** this is fixed. An install that already shows this error opens the setup window after you close the message — finish it and launch again.

## Build fails with error 4551

Windows **Smart App Control** or **Device Guard** blocked the build. The launcher log explains this. Allow the build tool or turn the protection off for the build. Development note for v3.6.0: the log now names the blocking feature.

## "Access is denied" when choosing a drive root

Pick a writable folder instead of a drive root such as `C:\` or `D:\`. Since v3.6.0 the launcher explains this before the download starts.

## winget is missing

Install **App Installer** from the Microsoft Store. The first runner Install needs winget to fetch Git, Visual Studio Build Tools for C++ and Rust.

## GitHub answers 451 or downloads fail with SSL

- Launcher updates: when GitHub cannot be reached or answers 451, the update is taken from `git.gtahub.st/github/isaac-btw--AmericasLauncher`.
- Vodka downloads: the card notes that your Internet Service Provider may be blocking GTAHub; a **VPN can be used to download** (not to play).
- A slow release answer waits up to 60 seconds, and a cut-off Vodka download is retried up to three times.

## Vodka shows "project stopped"

Expected since v3.5.9. Vodka's last release is **0.9.2**. Use **Vodka Continued** or **Vodka-RDNA** for newer builds.

## LMB asks for Native Setup

From LMB v0.9.0 the game needs **LMB's Native Setup once**. Until it is done, **Launch Game** opens the LMB window so you can finish it. LMB setup, launch and game startup logs are shown in the launcher log.

## The first Install takes a long time

The first Install downloads Git, Visual Studio Build Tools for C++, Rust and, for some runners, PowerShell 7, then downloads and builds the runner. Later installs and updates reuse those tools.

## The launcher does not start

- Confirm Windows 10/11 x64 and that `setup.exe` is saved in a folder you can write to.
- Check `%LOCALAPPDATA%\AmericasLauncher` for configs and logs.
- Windows Defender or another antivirus may block a newly downloaded executable — allow it in the antivirus.
- If GitHub is unavailable in your country, launcher updates fall back to the `git.gtahub.st` mirror.

## Saves are not listed

Open the **Save** page — cards are closed by default. Each runner has its own card; press **Open save folder**. Coroq saves live in `%LOCALAPPDATA%\coroq\data` and are included in Saves Found and backups.

## Mods are not loading

- Some mods need **VISE** or **ViceHook** first.
- **Coroq** mods are not supported yet.
- Use **Review install** to check the destination and the SHA-256 before installing.
- Only install mods from authors you trust — mods can run code when the game starts.

## Need more help

Read [Runners](runners.md), [Settings](settings.md) and [FAQ](faq.md), or open an issue in the upstream repository `isaac-btw/AmericasLauncher`.
