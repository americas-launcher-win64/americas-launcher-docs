# Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 10 or 11 (64-bit) |
| **GPU** | Direct3D 12 capable GPU |
| **Package manager** | [winget](https://learn.microsoft.com/windows/package-manager/) (App Installer) |
| **Disk & network** | Several GB of free disk space and an internet connection for the first setup |
| **Game files** | Your own unpacked GTA VI Xbox Series files in a folder on your PC |

## What the launcher installs for you

On the first **Install**, Americas Launcher fetches the build tools a runner needs with winget:

- **Git**
- **Visual Studio Build Tools for C++**
- **Rust** (`rustup`)
- **PowerShell 7** for some runners

Runner sources are downloaded from public repositories. To avoid sign-in prompts, Git runs without the system and global Git configuration.

## Proxy and certificates

If your network requires a proxy or a private certificate authority, set one of these for the launcher process before opening it:

| Variable | Use |
|---|---|
| `HTTPS_PROXY` | Proxy for runner downloads |
| `GIT_SSL_CAINFO` | Custom CA bundle |

Git also accepts proxy and CA overrides supplied through `GIT_CONFIG_COUNT`, including settings for a specific HTTPS address. Keep certificate verification enabled.

## .NET

The release package is **self-contained** — players do not need to install .NET. The **.NET 8 SDK** is required only to build Americas Launcher from source:

```powershell
git clone https://github.com/isaac-btw/AmericasLauncher.git
cd AmericasLauncher/src/AmericasLauncher
dotnet run
```

## Game files

Americas Launcher does not include, download or distribute games, keys or console SDK files. It is intended for games you legally own, unpacked on your own PC.
