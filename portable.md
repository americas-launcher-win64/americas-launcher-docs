# Portable mode

Close the launcher and create an empty `portable.txt` file next to `setup.exe` in a writable folder. The next start uses a separate `LauncherData` folder there for:

- settings,
- logs,
- exported saves,
- downloaded source,
- the default pipeline cache,
- the default Vodka and movable CNF folders.

Remove the marker while the launcher is closed to switch back. Neither action copies or deletes your existing data.

## What portable mode does not cover

This setting covers the launcher and runners that support these folder choices. Fixed locations such as **Gimzzy**, **Darner** and **ReVIctory**, Windows components and build tools can still use `%APPDATA%` / `%LOCALAPPDATA%`. Custom folders and game paths keep their saved absolute paths — check them after changing drives.

## Moving to another drive

If you move the launcher data folder to another drive and link it back, installing and updating runners still works (fixed in v3.6.0).
