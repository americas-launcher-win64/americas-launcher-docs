# Runners

A runner is a GTA VI compatibility layer that Americas Launcher sets up, updates, builds and launches. One launcher window has one card per runner, so choosing a runner from **Home** or from a page reaches the same state.

<p align="center"><img src="https://pichostttt.top/americas-launcher-gta6-2.jpg" width="900" alt="Americas Launcher — Larp Based Runners"></p>

## Pages

| Page | What it does |
|---|---|
| **Launch** | Runner cards — **FoxHound**, **ReVIctory** and others; **Coroq**, **Tequila**, **MiniXS** live on **Launch Game** |
| **Larp Based Runners** | Four cards: **Larpcity (Community)**, **Larp-AMD**, **Original CNF** and **Vodka** (plus **Gimzzy** in newer builds). Click a card to open its steps and log; only one runner is open at a time |
| **Darner** | **Install last** (newest `darner.exe`), **Install old** (pick an earlier release), **Check for updates**, **Play with Framegen** and the **Runtime** buttons |
| **Launch Game** | **Coroq**, **Tequila**, **MiniXS**, **Darner** and other one-click runners |

## Built-in runners

| Runner | Source | Notes |
|---|---|---|
| **Vodka** | `git.gtahub.st/github/git.vodka.build--skuza--vodka` | skuza's Direct3D 12 layer. Project stopped at **0.9.2** |
| **Vodka-RDNA** | `git.gtahub.st/VGLALALA/vodka-rdna` | AMD RDNA build of Vodka, built from source |
| **Vodka Continued** | `git.gtahub.st/ClemEsBot1/vodka-continued` | Community continuation with stream budget and VRAM limit settings |
| **Larpcity (Community)** | `github.com/larpcity/larp` | Separate runner in `%LOCALAPPDATA%\CNF-Larp-Community`; FULL and UPDATE zips; in-launcher Game Settings |
| **Larp-AMD** | `github.com/iceboerg00/larp-amd` | LARP runner for AMD GPUs, installed in `%LOCALAPPDATA%\CNF-Larp-AMD` |
| **Original CNF** | `git.gtahub.st/recklessfish/CNF-Larp` | The original CNF build |
| **Gimzzy** | — | Gimzzy CNF-based runner |
| **Larp More Better (LMB)** | `github.com/larp-more-better/larp-more-better` | General-purpose Windows x64 compatibility runtime; v0.9.0+ needs LMB's Native Setup once |
| **Darner** | `git.gtahub.st/TrustNo1/Darner` | Old NVIDIA VIctory build with its own page and Runtime downloads |
| **FoxHound** | `git.gtahub.st/github/readmet3xt-lab--foxhound` | Standalone runner with its own settings window (F1 in game) |
| **ReVIctory** | `github.com/ReTerryDavis/ReVIctory` | Rebuilt VIctory runner |
| **VIctory - SandBar** | `github.com/SandBar-developer/VIctory-SandBar` | SandBar's VIctory fork |
| **VIctory - Bogdy** | `git.victorybogdy.com/victory-bogdy/victory-bogdy` | AMD-tuned VIctory fork |
| **Coroq** | `git.gtahub.st/InternalEXE/coroq` | By InternalEXE; starts the game directly; 7-page Game Settings; saves in `%LOCALAPPDATA%\coroq\data` |
| **Tequila** | `github.com/recompdev/tequila` | By recompdev; runs `launch.exe` from `%LOCALAPPDATA%\tequila` |
| **MiniXS** | — | Lightweight runner by Androtim; runs `MiniXS.exe` from `%LOCALAPPDATA%\minixs` |
| **Project-Kovak** | — | Solution runner for GTA VI on PC |
| **Custom Runner 1–3** | your GitHub repository | Builds like a VIctory fork: `cargo build --release`, output `target\release\victory.exe` |

## Recommended runners

The **Home** page lists the runners recommended for each graphics card:

| Graphics card | Runners |
|---|---|
| **NVIDIA** | Vodka, Larpcity (Community), Original CNF |
| **AMD** | Larpcity (Community), Larp-AMD, ReVIctory |

## Larp Based Runners

Each of the LARP runners has the same steps:

1. **Get the runner:** **Install** (newest release, or **Install old** for an earlier one), **Check for updates** and the **GitHub** button.
2. **Play:** one **Play** button with a **Series S / Series X** switch and **Stop**. These run `series-s.cmd` or `series-x.cmd` in the runner's folder.
3. **Game Settings:** open after the first run to edit the title's settings for the next start (Memory, Controls, HDR10, Display).

Every install runs `configure.cmd` afterwards and fills in the Game Folder. Files that already exist in `data` and `mods` are never overwritten or deleted — only new files from the ZIP are added.

## Custom runners

In **Settings → Runners & Storage → Custom Runners**, add up to three runners of your own. Paste a GitHub repository URL (without `.git`). The repository must build like a VIctory fork:

```text
cargo build --release
target\release\victory.exe
```

## Starting a runner from a shortcut

```text
setup.exe --play cnf-community --console x --exit-on-close
```

See [Shortcuts](shortcuts.md) for every option.
