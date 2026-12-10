<img src="icon.png" width="128" alt="mac-clean icon">

# mac-clean

A simple script to find the cause and reclaim space when macOS "System Data" grows abnormally large.

I made it to fix a problem on my own Mac, and I'm sharing it publicly in case it helps others.

## Background

- When "System Data" grows, hidden system folders are often the culprit.
- Real case: a broken icon cache (`/Library/Caches/com.apple.iconservices.store`) grew to 155GB. Deleting it is safe; macOS recreates it.

## What it does

1. Frees space immediately by deleting caches that macOS recreates.
   - `~/Library/Caches/*`
   - npm cache and pnpm store (when installed)
2. Shows the size of hidden system folders.
   - `.Spotlight-V100`, `.fseventsd`, `.DocumentRevisions-V100`, the Spotlight database, and `/private/var/folders`
3. Deletes the icon cache if it is 1GB or larger, then restarts the related processes.
4. If the Spotlight index or fseventsd logs exceed 10GB, asks whether to reset them. It only runs if you answer `y`.

## Usage

```bash
chmod +x mac-clean
./mac-clean
```

To use it regularly, put it on your PATH:

```bash
cp mac-clean /usr/local/bin/mac-clean
mac-clean
```

## Requirements

- macOS only.
- An admin password (`sudo`) is needed to read some folders.
- Terminal needs **Full Disk Access** to see hidden folder sizes properly.
  - System Settings > Privacy & Security > Full Disk Access, enable Terminal, then reopen Terminal.

## ⚠️ Caution

- Use with caution. This script deletes caches and system logs.
- Read it first and understand what it deletes before running it.
- Rebuilding the Spotlight index can take a few hours, and search may be slow during that time.
- After deleting fseventsd logs, restart. macOS recreates them.
- Don't run it during important work or without a backup.
- You are responsible for your use.

## License

MIT License. See `LICENSE` for details.
