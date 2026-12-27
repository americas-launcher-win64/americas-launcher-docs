# Shortcuts and command line

The launcher can start a runner directly, for example from a desktop shortcut or a non-Steam game in Steam (for Steam Remote Play). It does the same as the **Play** button: the Series S/X choice, HDR and monitor placement. A shortcut keeps working after you move the CNF folder.

```text
setup.exe --play cnf-community --console x --exit-on-close
```

## Options

| Option | What it does |
|---|---|
| `--play <runner>` | Starts `cnf-original`, `cnf-community`, `cnf-amd`, `cnf-gimzzy`, `quickplay` (the runner set up in Quick Play on Home) or a runner id from the Launch list: `vodka`, `vodka-rdna`, `vodka-continued`, `sandbar`, `victory-bogdy`, `custom`, `custom2`, `custom3`, `nvidia` (Darner), `foxhound`, `revictory`, `coroq`, `tequila`, `minixs`, `lmb` |
| `--console s` / `--console x` | Series S or Series X, for CNF and Vodka. Applies to this start only; your saved choice stays as it is |
| `--exit-on-close` | Closes the launcher when the game exits, so Steam sees the session end. Works with CNF and the runners on the Launch list |
| `--update` | Vodka and Vodka-RDNA: downloads the newest source on the installed channel (Stable or Experimental), builds it if it changed, then starts the game. A version picked with Select Version is started as it is |
| `--close-on-start` | Closes the launcher window as the runner starts |

## Steam

1. In Steam choose **Add a Game → Add a Non-Steam Game** and pick `setup.exe`.
2. Open its **Properties → Launch Options** and add the options, for example:

```text
--play cnf-community --console x --exit-on-close
```

3. When the launcher is started this way, **Auto Update** waits until the next normal start.

## Desktop shortcut

Create a shortcut to `setup.exe` and put the options after the target path, for example:

```text
"C:\Games\AmericasLauncher\setup.exe" --play vodka --console x
```
