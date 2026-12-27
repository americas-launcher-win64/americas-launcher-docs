# Settings

**Settings** has four tabs: **Launcher updates**, **Game**, **Runners & Storage** and **General**.

<p align="center"><img src="https://pichostttt.top/americas-launcher-gta6-3.jpg" width="900" alt="Americas Launcher — Settings"></p>

## Launcher updates

| Setting | What it does |
|---|---|
| **Check for Updates** | Checks GitHub Releases for a newer launcher version |
| **Auto Update** | Installs new versions when the launcher opens |
| **Limit startup update checks** | Checks at most once every 10 hours |

When GitHub cannot be reached or answers HTTP 451, the update is taken from `git.gtahub.st/github/isaac-btw--AmericasLauncher`.

## Game

| Setting | What it does |
|---|---|
| **Game Folder** | The folder with your unpacked game files |
| **Game Executable** | The `.exe` the launcher starts through runners |

The launcher remembers both, so you select them once.

## Runners & Storage

| Setting | What it does |
|---|---|
| **Custom Runners** | Add up to three runners of your own by GitHub repository URL (without `.git`); the repo must build like a VIctory fork |
| **Runners** | GitHub addresses of the built-in runners — click one to open its page in your browser |
| **Recommended Settings & Launch Options** | What each runner's project recommends for the GPU you choose on the Launch page; your own options win |
| **Storage & Cache** | Disk space used by installed runners and the shader cache; **Cool Start (Reset)** removes installed runners, the pipeline cache, CNF runner folders and the ReVIctory folder. Game Folder, Game Executable, saves (`data`) and `mods` are kept |
| **Review Before Build** | Splits Install / Update into **Update Source** (download code) and **Build** (compile it), so you can check the code before building |

## General

Pick the launcher language and toggle the launcher switches. Supported languages: English, Russian, Ukrainian, Spanish, French, Turkish, Polish, Portuguese (BR), Simplified and Traditional Chinese, Catalan, Galician, Italian, Persian, Arabic and Thai. Logs and release notes stay in English; Persian and Arabic use a right-to-left layout.

## Recommended settings

The **Launch** page asks which GPU you have and shows the settings each runner recommends for it. You can still override launch options yourself — custom options win over recommended ones.

## Launcher data location

By default the launcher keeps settings, logs, exported saves, downloaded runners, the pipeline cache and default runner folders in `%LOCALAPPDATA%\AmericasLauncher`. To keep everything beside the executable, see [Portable mode](portable.md).
