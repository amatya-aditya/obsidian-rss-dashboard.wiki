# Dashboard Configuration

This page covers the core configurations for setting up and managing your RSS Dashboard, specifically focusing on customizing your feed views and choosing the optimal data storage architecture for your vault.

## Feed View UI Configurations

RSS Dashboard offers multiple customizable views and UI settings to organize how you consume content:
* **Main Dashboard & Feed Views**: The interface is fully responsive on desktop, Android, and Apple devices, and seamlessly supports Obsidian's native light and dark modes.
* **Article Reader View**: A built-in article reader fetches full content and converts it to Markdown, allowing for a cleaner reading experience directly inside the dashboard. 
* **Media Integration**: YouTube and podcast feeds feature an integrated player. The dashboard tracks media progress, so you can resume videos and podcasts exactly where you left off. YouTube embeds utilize Privacy Enhanced Mode.
* **Organization & Pagination**: Feeds can be grouped into nested folders and tagged for quick filtering (e.g., filtering by read status, starred, saved, or age). You can also configure paginated article lists with custom page sizes and sort articles by newest, oldest, or group them by feed, date, or folder.

## Data Storage Architecture

The plugin supports three distinct data storage modes to balance simplicity with multi-device sync reliability. By default, you can configure these options in **Settings -> RSS Dashboard -> General**.

> **Recommended: Shard Storage v2**. This is the most recent architecture and supports multi-device sync. *Note: Vault Shards (v1) and Legacy JSON will soon be deprecated.*

> **Note:**  The period before the folder name (like .rss-dashboard-data/feeds) denotes a hidden folder and may not sync properly if applied. Sync works best when the period is removed and the path becomes visible.

### Legacy JSON
* **How it works**: Stores all feed history and metadata inside a single, monolithic `data.json` file.
* **Location**: Isolated within the `.obsidian/plugins/rss-dashboard/` folder.
* **Best for**: Simple, single-device setups. It has poor sync robustness for large vaults, as the massive file is rarely sync-friendly.

### Vault Shards (v1)
* **How it works**: Moves away from a monolithic file by storing article history in separate, per-feed JSON "shard" files. User state data (like read status, starred, tags, saved items, and playback progress) is embedded directly within each feed's shard.
* **Location**: Stored in a vault folder of your choice (e.g., `.rss-dashboard-data/feeds`). 
* **Best for**: Users wanting vault-based history that is easier to inspect. It offers moderate sync robustness, though minor conflicts can still occur.

### Shard Storage v2
* **How it works**: The most robust and modern storage architecture. It retains the per-feed shard files but strictly separates user state from feed content. The per-feed shards hold the content, while a distinct `user-state.json` file stores all fast-changing state data (read, starred, tags, saved, playback progress). 
* **Location**: Feed shards are in the vault folder, and `user-state.json` is stored alongside the metadata file. Upgrading to v2 automatically forces your metadata storage to a "vault-location" mode (updating the schema to v2).
* **Best for**: Multi-device sync and maximum portability. Splitting the frequently updated user state from stable feed content dramatically reduces sync conflicts.

## Metadata Storage Options

Some 3rd party sync platforms will not sync data that is hidden with a preceding . before your folder path. This feature allows these files to become visible, improving sync reliability. You can manually configure where your plugin configuration, feed definitions, and folder organization (`data.json`) are stored:

* **Plugin Default**: Keeps metadata isolated in `.obsidian/plugins/rss-dashboard/` (best for local-only setups). 
* **Vault Location**: Moves the file to a standard vault directory (like `.rss-dashboard-data`) so that it syncs alongside your notes across devices. 