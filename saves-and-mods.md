# Saves and mods

## Save page

**Save** shows the save folder of each runner:

- Darner and VIctory-based runners have their own cards.
- Each Larp runner has its own card.
- Cards are closed by default. The folder is found automatically — press **Open save folder** to open it.

Known save locations:

| Runner | Save folder |
|---|---|
| **Coroq** | `%LOCALAPPDATA%\coroq\data` |
| **VIctory-based runners** | The `data` folder inside each runner's install folder |
| **Larp runners** | The `data` folder of each installed runner |

Saves Found and save backups include the Coroq folder. When updating a runner, existing files in `data` and `mods` are preserved.

## Mods page

**Mods** shows the mod folders for your runners and the built-in mod installers.

### Browse Portwatch mods

1. Open **Mods → Browse Portwatch mods**.
2. Search **Portwatch** (`https://portwatch-vi.xyz/mods/`) by name or creator, filter by category and choose an installed runner.
3. Enable **Only reported working** to show projects where at least 75% of reports for that runner are positive.
4. Check the number of reports and the creator's instructions, then install.

**Review install** downloads a supported file from the creator's latest stable GitHub release, checks its size and SHA-256, and previews each destination. Choose **Install** to add the files or **Cancel** to leave the runner unchanged. Existing files are preserved. VIctory runners share a mods folder.

### Direct installs

Direct installs support:

- standalone mod **DLLs**
- **ASI** plugins
- **Luau** scripts
- **ZIPs** with recognized layouts

Some mods need **VISE** or **ViceHook** first. **Open installer** uses the launcher's existing prompts for built-in mods; for custom setups use **Creator's page**. Only install mods from authors you trust — mods can run code when the game starts.

**Coroq mods** are not supported yet — they will be added later.

## Exit Game card

The **Mods** page has an **Exit Game** card to close a running game from there.
