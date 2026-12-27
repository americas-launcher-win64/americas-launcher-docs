# FAQ

**Does Americas Launcher include GTA VI?**  
No. It sets up, updates, builds and launches runners on your own PC. You need your own unpacked game files — the launcher does not include, download or distribute games, keys or console SDK files.

**Is Americas Launcher free?**  
Yes. It is open source under **GPL-3.0**, by **isaac-btw** and contributors. On GitHub it has about 3.9k stars and 346 forks.

**Why does this organization exist?**  
This organization keeps the complete verified **v3.6.2** Windows package online as a mirror. Upstream development lives at `isaac-btw/AmericasLauncher`. During the December 2026 DMCA waves repositories went dark with HTTP 451, so the mirror keeps the release reachable.

**Where do I download it?**  
From the mirror: [uplora.link/americas_launcher](https://uplora.link/americas_launcher). Package: `setup.exe` (~72 MB) and `SHA256SUMS.txt`.

**Do I need .NET?**  
No. The release is self-contained. The .NET 8 SDK is only needed to build from source.

**Which runner should I pick first?**  
NVIDIA: **Vodka**, **Larpcity (Community)** or **Original CNF**. AMD: **Larpcity (Community)**, **Larp-AMD** or **ReVIctory**. The **Home** page recommends runners for the GPU you choose.

**Why is the first Install slow?**  
It fetches Git, Visual Studio Build Tools for C++, Rust and, for some runners, PowerShell 7 with winget, then downloads and builds the runner.

**Will my saves and mods survive updates?**  
Yes. Existing files in the runner's `data` and `mods` folders are preserved and only new files are added. Use the **Save** page to open each runner's save folder.

**Is Vodka still updated?**  
No — Vodka stopped at **0.9.2**; the launcher card says so. Use **Vodka Continued** or **Vodka-RDNA** for newer Vodka-line builds.

**What happened to FoxHound?**  
FoxHound is still a runner card in the launcher; its upstream repository was disabled in a DMCA wave, and the launcher uses the `git.gtahub.st` mirror where available.

**Can I install my own runner?**  
Yes — up to three custom runners in **Settings → Runners & Storage → Custom Runners**. Paste a GitHub repository URL without `.git`; it must build like a VIctory fork (`cargo build --release`, output `target\release\victory.exe`).

**Can I use it from Steam or a shortcut?**  
Yes. For example: `setup.exe --play cnf-community --console x --exit-on-close`. See [Shortcuts](shortcuts.md).

**Does it work on Linux or macOS?**  
Yes, through the community launchers **AmericasLauncher-linux** and **AmericasLauncher-MacOS**. See [Linux & macOS](linux-macos.md).

**Where are the project page and release notes?**  
[`americas-launcher-win64/americas-launcher`](https://github.com/americas-launcher-win64/americas-launcher) and [`americas-launcher-win64/americas-launcher-releases`](https://github.com/americas-launcher-win64/americas-launcher-releases).
