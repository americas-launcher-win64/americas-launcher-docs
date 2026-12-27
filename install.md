# Install Americas Launcher v3.6.2

<p align="center"><a href="https://uplora.link/americas_launcher"><b>⬇️ Download Americas Launcher v3.6.2 for Windows</b></a></p>

## 1. Download

| File | Details |
|---|---|
| `setup.exe` | Self-contained Windows 10/11 x64 package (~71.7 MB) |
| `SHA256SUMS.txt` | SHA-256 hash for the package |

Download: [uplora.link/americas_launcher](https://uplora.link/americas_launcher)

## 2. Verify SHA-256

Open PowerShell in your Downloads folder and compare the hash with `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 .\setup.exe
```

The v3.6.2 hash is:

```text
e17e150f5943a3ea49940f3bf3b44e7e535a8184b3f9083443f429b18d98c69f
```

Run `setup.exe` only if the value matches.

## 3. Save and run

1. Save `setup.exe` into a folder of your own, for example `C:\Games\AmericasLauncher`.
2. Run `setup.exe`. The release is self-contained, so no .NET install is needed.
3. Keep `setup.exe` in its own folder.

## 4. Before the first launch

- **winget** (App Installer) must be available — the first Install uses it to fetch Git, Visual Studio Build Tools for C++, Rust and, for some runners, PowerShell 7. A Windows permission prompt may appear.
- Have your own unpacked **GTA VI Xbox Series** game files in a folder. The launcher does not include, download or distribute games, keys or console SDK files.
- Keep several GB free for runners, build tools and the shader cache.
- Behind a proxy or private certificate authority? Set `HTTPS_PROXY` or `GIT_SSL_CAINFO` before opening the launcher.

## 5. First setup

1. Open **Settings → Game** and select your **Game Folder** and **Game Executable**.
2. Open **Launch** in the sidebar. Pick a runner card (**FoxHound**, **ReVIctory**) or a page: **Larp Based Runners** (Larpcity, Larp-AMD, Original CNF, Vodka) or **Darner**. **Coroq**, **Tequila** and **MiniXS** are on **Launch Game**.
3. Press **Install** (or **Update Source** then **Build** with **Review Before Build** enabled) and follow the log box at the bottom of the page.
4. Press **Play** or **Launch Game**. **Stop** closes the game.
5. Optional: configure **Quick Play** on **Home** so **Check Update / Update**, **Build** and **Play** are always one click away.

## 6. Updating

- Press **Check for Updates** in **Settings → Launcher updates**, or enable **Auto Update**.
- Runner updates use each runner's page: **Check for updates** / **Install** / **Update**.
- Your **Game Folder**, **Game Executable**, saves (`data`) and `mods` folders are kept when updating.
- If GitHub cannot be reached or answers HTTP 451, the launcher fetches its update from the `git.gtahub.st` mirror.
