# OneDrive & SharePoint Sync for Obsidian (Poole Associates)

[![CI](https://github.com/Poole-Associates/obsidian-SharepointSync/actions/workflows/ci.yml/badge.svg)](https://github.com/Poole-Associates/obsidian-SharepointSync/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Poole-Associates/obsidian-SharepointSync)](https://github.com/Poole-Associates/obsidian-SharepointSync/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Sync an Obsidian vault with **OneDrive** or with a folder in a **SharePoint document library**, on desktop and mobile. It syncs in both directions, on file changes, and handles conflicts.

This is Poole Associates' build of [OneDrive Sync](https://github.com/JeffSteinbok/obsidian-onedrive) by Jeff Steinbok (MIT licensed). It installs as its own plugin, **OneDrive Sync (Poole Associates)** (id `onedrive-sync-poole`), through [BRAT](#-installation), not the community store. It is not an official Microsoft plugin, and it isn't maintained by the original author.

📖 [How It Works](docs/HOW_IT_WORKS.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Advanced Usage](docs/ADVANCED.md) · [Development](docs/DEVELOPMENT.md)

## ✨ Features

- **SharePoint document libraries** — Work and school accounts can sync a vault with a SharePoint library, or a folder in one. Find the library by name, or paste a link to it. See [SharePoint Document Libraries](docs/ADVANCED.md#sharepoint-document-libraries).
- **Personal OneDrive** — No app registration needed: just connect and sign in.
- **Work and school OneDrive** — Entra ID (Microsoft 365) accounts are supported with a one-time app registration. See [Account Types](docs/ADVANCED.md#account-types).
- **Shared folders** — Sync a folder someone shared with you, via a shortcut in your OneDrive.
- **Mobile-first** — Device code sign-in works on iOS and Android with no redirects.
- **Event-driven sync** — Syncs when files change, not on a fast polling loop. Good for battery life.
- **Two-way, with conflict handling** — Last write wins, keep both copies, or decide each time.
- **Two access modes** — App Folder (isolated) or Full Access (any folder, shareable). Work and school accounts always use Full Access.
- **Pull-only mode** — (Experimental) One-way sync from the cloud, for read-only vaults or recovery.

### What this build adds to the original

| Change | Why it matters |
| --- | --- |
| SharePoint library picker ("Find a document library", "Open a SharePoint link") | Pick a SharePoint library or folder from inside Obsidian. It needs no extra permission beyond `Files.ReadWrite.All`. |
| Resync on HTTP 410 from Microsoft Graph | When a saved change-tracking token expires (common on work accounts), the plugin rescans instead of failing the sync. |
| Same-size edits detected by `quickXorHash` | An edit that keeps a file's size now syncs on OneDrive for Business and SharePoint, which don't provide the `sha1Hash` the check used to rely on. |
| Separate plugin id and sign-in | The store's "OneDrive Sync" can't overwrite this build. The two never share settings or tokens. |
| GitHub releases for BRAT | Install and update straight from this repository. |

## Why this over native OneDrive file sync?

- **Skips device-specific clutter** — workspace UI state files (`.obsidian/workspace*.json`) are intentionally excluded.
- **Faster content sync behavior** — sync is event-driven on vault file changes instead of waiting for generic file-system polling cycles.
- **Built-in merge/conflict handling** — choose overwrite, duplicate, or manual resolution instead of relying on last-writer-wins file sync behavior.

## 🚀 Installation

### With BRAT (recommended)

1. If the store's **OneDrive Sync** is installed in this vault, disable or uninstall it first (Settings → Community plugins). Two sync plugins on one vault would fight over the same files.
2. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat) from Community plugins, and enable it.
3. In BRAT's settings, choose **Add Beta Plugin**, enter `Poole-Associates/obsidian-SharepointSync`, and choose **Add Plugin**.
4. In Settings → Community plugins, enable **OneDrive Sync (Poole Associates)**.
5. Set it up as below.

BRAT installs the latest published release and keeps it updated.

### Manual

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/Poole-Associates/obsidian-SharepointSync/releases/latest).
2. Put them in `<vault>/.obsidian/plugins/onedrive-sync-poole/`. The `.obsidian` folder is hidden, so turn on hidden files in Finder or File Explorer.
3. Restart Obsidian, then enable **OneDrive Sync (Poole Associates)** in Settings → Community plugins.

Repeat on each device; the plugin doesn't sync itself. Settings and sign-in are separate from the store version, so you connect again even if you used that before.

## 🔧 Setup

### Personal Microsoft account

1. Settings → **OneDrive Sync (Poole Associates)** → **Connect to OneDrive**.
2. Open [microsoft.com/devicelogin](https://microsoft.com/devicelogin), enter the code shown, sign in and accept the permissions.
3. Back in Obsidian, choose **I've completed authentication**. The vault starts syncing.

Personal accounts sign in through the original project's app registration, so Microsoft's consent screen shows that app's name. To use your own registration instead, see [Custom Client ID](docs/ADVANCED.md#custom-client-id).

### Work or school account (OneDrive or SharePoint)

1. **Once per organisation:** an Entra ID admin creates an app registration, as described in [Work or school (Entra ID) accounts](docs/ADVANCED.md#work-or-school-entra-id-accounts):
   - delegated permissions `User.Read`, `offline_access` and `Files.ReadWrite.All`;
   - public client flows allowed;
   - admin consent granted.
2. In the plugin's settings:
   1. Under **Authentication**, set **Account type** to **Work or school (specific organization)** and paste the **Tenant ID**.
   2. Under **Advanced**, turn on **Use custom client ID** and paste the app's **Application (client) ID**.
3. Choose **Connect to OneDrive** and sign in with the device code, as above.
4. Under **Sync Folder**, next to **Remote folder**, choose **Browse...**:
   - For **SharePoint**, use **Find a document library** (type a word from the library's or team's name), or paste a folder's **Copy link** into **Open a SharePoint link**. Then browse to the folder and choose **Use this folder**.
   - For **your own OneDrive**, browse under **My files** and choose **Use this folder**.

For SharePoint, a whole library, or a library set aside for the vault, is the most proven setup. Change tracking inside a subfolder of a library relies on behaviour Microsoft documents only for a library's root. See the [SharePoint limitations](docs/ADVANCED.md#limitations).

### Configuration

| Setting                  | Description                                                                                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sync Interval**        | Set to 0 for manual-only sync (recommended for battery)                                                                                                                   |
| **Delay Before Syncing Changes** | How long to wait after your last edit before auto-syncing (3s default, up to 60s). Longer delays batch continuous editing into fewer syncs |
| **Startup Sync Delay**   | Delay before the first sync after the plugin finishes initializing (0 = disabled, 10s recommended)                                                                                                      |
| **Conflict Resolution**  | Last write wins (default), create duplicate, or manual                                                                                                                    |
| **Sync App Settings**    | Optional — sync `.obsidian/app.json`, `.obsidian/appearance.json`, and `.obsidian/hotkeys.json` to keep appearance and hotkeys consistent across devices                  |
| **Sync Plugins**         | Optional — sync plugin lists, manifests, and binaries (`main.js`, `styles.css`)                                                                                           |
| **Sync Plugin Data**     | Optional — also sync each plugin's `data.json`. Requires Sync Plugins; this plugin's own data remains device-local                                                         |
| **Sync CSS Snippets**    | Optional — sync CSS snippets from `.obsidian/snippets/` to keep custom styles consistent across devices                                                                   |
| **Sync Bookmarks**       | Optional — sync `.obsidian/bookmarks.json` to keep bookmarks consistent across devices                                                                                    |
| **Pull-Only Mode**       | (Experimental) Download changes from OneDrive but never upload local edits. Useful for read-only vaults or backup recovery. Enable under Settings → Experimental          |
| **Debug Logging**        | Enable for troubleshooting. Writes a daily note under `_OneDriveSyncLogs/YYYY-MM-DD.md` (device-local, never synced), stamped with the plugin version and current config |

For advanced settings (reset sync token, reconcile from cloud, custom client ID, experimental performance options), see [Advanced Usage](docs/ADVANCED.md).

### Commands

Available via the command palette (`Ctrl/Cmd+P`), under **OneDrive Sync (Poole Associates)**:

- **Sync now** — trigger a manual sync immediately
- **Connect to OneDrive** / **Disconnect from OneDrive** — manage authentication
- **Force full sync (re-download everything)** — clear sync state and re-pull all files from cloud
- **Reconcile from cloud (cloud-as-truth recovery)** — destructive recovery; see Reset vs. Reconcile below
- **Show sync conflicts** — open the conflict resolution view

### Reset vs. Reconcile — which one?

| Symptom                                                              | Use                      |
| -------------------------------------------------------------------- | ------------------------ |
| "Plugin lost track of state, want a fresh re-read from cloud"        | **Reset sync token**     |
| "Files I deleted on another device are still here"                   | **Reconcile from cloud** |
| "I have files that pre-date the plugin and they need to be in cloud" | **Reset sync token**     |
| "Vault has cruft that doesn't exist in OneDrive — wipe it"           | **Reconcile from cloud** |

**Reset sync token** is upload-biased: local always wins, so any local-only file gets pushed to cloud on the next sync. **Reconcile from cloud** is the opposite: cloud always wins, local-only files get deleted (with a confirmation prompt for large deletes). Empty folders left behind by reconcile are pruned automatically — except folders that also exist in OneDrive.

### Files always excluded from sync

The plugin hardcodes these exclusions for safety:

- `.obsidian/plugins/onedrive-sync-poole/` — the plugin's own folder is **always excluded** (and so is the store version's `onedrive-sync/` folder) to prevent syncing its `data.json` (which contains sync state and configuration) and to avoid self-downgrade scenarios where one device overwrites another's plugin binary. Authentication tokens are stored separately using Obsidian's [SecretStorage API](https://docs.obsidian.md/plugins/guides/secret-storage), not in `data.json`.
- `.obsidian/workspace*.json` — per-device UI state (Obsidian Sync excludes these too)
- `_OneDriveSyncLogs/` — device-local debug logs

### Optional: `.syncIgnore`

Create a `.syncIgnore` file at your vault root to exclude files/folders from sync. See [Advanced Usage](docs/ADVANCED.md#syncignore-file) for details.

## 🔒 Access Modes

|                 | App Folder (Default)                                       | Full Access                                          |
| --------------- | ---------------------------------------------------------- | ---------------------------------------------------- |
| **Permissions** | Minimal — isolated app folder                              | Full OneDrive access                                 |
| **Scopes**      | `User.Read`, `Files.ReadWrite.AppFolder`, `offline_access` | `User.Read`, `Files.ReadWrite.All`, `offline_access` |
| **Location**    | `/Apps/ObsidianOneDrive/`                                  | Anywhere you choose                                  |
| **Sharing**     | No                                                         | Yes — share via OneDrive                             |
| **Browseable**  | Not easily                                                 | Yes — visible in OneDrive web/app                    |
| **Best for**    | Personal vaults, privacy-focused                           | Shared/family vaults                                 |

To switch modes: Settings → OneDrive Sync (Poole Associates) → Access Mode, then disconnect and reconnect. Work and school accounts always use Full Access: Microsoft doesn't offer the App Folder permission to them.

## 👥 Sharing Your Vault (Full Access Mode)

1. Enable **Full Access** mode and set your sync folder path (e.g., `/Documents/MyVault`)
2. In OneDrive web/app, share that folder with others ("Can edit")
3. **They don't need the plugin!** They just use OneDrive's native sync:
   - **Desktop**: Accept the share → OneDrive syncs locally → open folder as vault in Obsidian
   - **Mobile**: Accept the share → "Make available offline" in OneDrive app → open as vault

**Tip**: Use "Create duplicate" conflict resolution to avoid overwriting each other's changes.

## 📱 Mobile Support

This plugin is designed with mobile as a **primary target**:

- **Device Code Flow** — no custom URL schemes or redirects needed
- **Event-Driven Sync** — only syncs when files change (battery-efficient)
- **iOS**: Use Safari to complete authentication
- **Android**: Use Chrome or your default browser

## Security & Privacy

- **Authentication tokens** (OAuth access and refresh tokens) are stored using Obsidian's [SecretStorage API](https://docs.obsidian.md/plugins/guides/secret-storage), which keeps them outside of `data.json` and in a platform-appropriate secure store. They are never written to files that could be accidentally synced or exposed. Their names carry this plugin's id, so they are never shared with the store version of OneDrive Sync.
- **The plugin's own folder** (`.obsidian/plugins/onedrive-sync-poole/`) is always excluded from sync. Even though tokens are no longer in `data.json`, the exclusion remains to prevent self-downgrade (one device overwriting another's plugin binary) and to keep device-specific sync state separate.
- **No data leaves your Microsoft 365 / OneDrive** — the plugin communicates directly with Microsoft Graph. There is no intermediary server.
- **Vault file enumeration** — the plugin reads your vault's file list to determine what to sync. This is inherent to any sync tool, but the information never leaves your device except as uploads to your own OneDrive.

## 📦 Releases (maintainers)

1. On GitHub, go to **Actions → Release Automation → Run workflow**, on `main`. Pick **patch**, **minor** or **major**.
2. The workflow tests and builds the plugin, commits the version bump to `main`, tags it, and creates a **draft** release with `main.js`, `manifest.json` and `styles.css`.
3. Check the draft on the [Releases](https://github.com/Poole-Associates/obsidian-SharepointSync/releases) page and choose **Publish release**. BRAT only sees published releases.

## Credits and license

Based on [OneDrive Sync](https://github.com/JeffSteinbok/obsidian-onedrive) by Jeff Steinbok, under the [MIT License](LICENSE), which this build keeps. Poole Associates' changes are under the same license. Neither this build nor the original is an official Microsoft product.
