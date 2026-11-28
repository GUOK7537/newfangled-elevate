<h1 align="center">Newfangled Elevate - App Launcher and Workspace Hub on Windows 10/11</h1>

<p align="center"><i>Newfangled Elevate is a launch-and-switch hub for Windows power users, admins, and multi-tool workflows. It groups daily apps, files, folders, and shortcuts into one managed surface. This page documents requirements, configuration paths, shortcuts, CLI flags, and fixes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7c3aed?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Newfangled Elevate on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://guok7537.github.io/newfangled-elevate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Newfangled Elevate sits between the shell and your working set: it launches items, keeps them grouped, and switches context without minimizing anything manually.

### What It Does

Elevate indexes launch targets (executables, documents, folders, URIs, scripts) into named groups and serves them through a single window, a tray menu, and hotkeys. Group state, pinned items, and window-focus rules persist between sessions.

### Who It Is For

Built for users running five or more tools concurrently: developers juggling editors and terminals, admins maintaining RDP and console sessions, and analysts hopping between spreadsheets and browsers. Single-app users will get little from the group model.

### What Ships in the Build

The installer deploys the GUI host (`Elevate.exe`), the helper binary (`elevate-cli.exe`), a shell extension for "Add to Elevate" on context menus, and default group templates. No background services beyond the per-user host process.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 1809 (x64) | Windows 11 22H2 or later |
| CPU | Dual-core 1.8 GHz | Quad-core 2.5 GHz or faster |
| RAM | 2 GB | 8 GB |
| Display | 1280x720, 100% scaling | 1920x1080, per-monitor DPI aware |
| Storage | 150 MB free | 500 MB free (index and cache headroom) |
| Launch targets | 10 items | 50+ items across 6+ groups |

## Key Features

* **Grouped Launch Board** , collects apps, files, folders, and URIs into named groups that render as a single switchable surface.
* **Global Hotkey Summon** , opens the hub over any foreground window without touching the taskbar.
* **Group Cycling** , rotates focus through a group's items in a fixed order with one keystroke.
* **Context Menu Hooks** , adds "Pin to Elevate" and "Add to Group" to Explorer right-click menus.
* **Tray Quick List** , exposes the last-used and pinned items from the notification area.
* **Per-Group Focus Rules** , applies minimize, restore, or new-instance behavior per target.
* **Portable Import/Export** , writes groups to a JSON profile that can be moved between machines.
* **CLI Automation** , launches, lists, and edits groups through `elevate-cli.exe` for scripts and scheduled tasks.

## Configuration

### Configuration files and folders

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Newfangled\Elevate\settings.json` | User settings: hotkeys, auto-start, update channel, log level |
| `%APPDATA%\Newfangled\Elevate\groups\` | One JSON file per group with items and launch arguments |
| `%LOCALAPPDATA%\Newfangled\Elevate\cache\` | Icon cache, index cache, and thumbnail data |
| `%LOCALAPPDATA%\Newfangled\Elevate\logs\` | Rotating log files (`elevate.log`, `elevate-cli.log`) |
| `%PROGRAMDATA%\Newfangled\Elevate\templates\` | Machine-wide default group templates applied to new profiles |
| `%PROGRAMDATA%\Newfangled\Elevate\policy.json` | Admin-enforced overrides (hotkey lock, telemetry off) |

### Key settings

| Setting | Default | Notes |
| --- | --- | --- |
| `hotkey.summon` | `Ctrl+Alt+Space` | Global summon hotkey; must not collide with IME or shell binds |
| `startup.autoLaunch` | `true` | Registers a per-user Run entry; disable via settings or CLI |
| `startup.startMinimized` | `true` | Host starts in tray without showing the board |
| `update.channel` | `stable` | Values: `stable`, `beta`, `pinned` |
| `logging.level` | `info` | Values: `error`, `warn`, `info`, `debug`, `trace` |
| `telemetry.enabled` | `false` | Opt-in usage counters; disabled by `policy.json` if set |
| `launch.singleInstance` | `true` | Reuses an existing window instead of spawning a duplicate |

## Mode Comparison

| Mode | Startup latency | RAM (host) | Hotkey scope | Best for |
| --- | --- | --- | --- | --- |
| Tray-only | ~180 ms | 45 MB | Global | Always-on background hub with minimal footprint |
| Board window | ~260 ms | 70 MB | Global | Users who pin the board to a second monitor |
| Group overlay | ~310 ms | 95 MB | Global | Rapid cycling during focused task bursts |
| CLI headless | ~90 ms | 12 MB | None | Scripted launches, scheduled tasks, CI-less automation |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Summon or hide the hub | `Ctrl+Alt+Space` |
| Open group switcher | `Ctrl+Alt+G` |
| Cycle to next item in active group | `Ctrl+Alt+Right` |
| Cycle to previous item in active group | `Ctrl+Alt+Left` |
| Pin or unpin focused item | `Ctrl+Alt+P` |
| Open focused item in new instance | `Ctrl+Shift+Enter` |
| Add clipboard path as new item | `Ctrl+Alt+V` |
| Copy focused item's launch path | `Ctrl+Alt+C` |
| Open settings | `Ctrl+Alt+,` |
| Close board without quitting host | `Esc` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--group` | `<name>` | Launch all items in the named group |
| `--item` | `<path or alias>` | Launch a single item by path or alias |
| `--list-groups` | none | Print groups and item counts as plain text |
| `--export` | `<file.json>` | Write the current profile to a JSON file |
| `--import` | `<file.json>` | Merge a JSON profile into the current user profile |
| `--set` | `<key>=<value>` | Apply a setting override for this invocation |
| `--no-tray` | none | Start headless without a notification-area icon |
| `--verbose` | none | Force `debug` log level for the run |

```bash
elevate-cli.exe --group "Morning Stack" --no-tray --verbose
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Item or group not found |
| `2` | Invalid argument or malformed flag |
| `3` | Profile locked by another running host |
| `4` | Target executable missing or access denied |

## Troubleshooting

### Summon hotkey does nothing

The global hotkey is swallowed by another application or the IME layer.
1. Open Settings and confirm `hotkey.summon` is set to a chord you expect.
2. Close IME tools, cloud clipboard utilities, and vendor hotkey daemons one at a time to isolate the conflict.
3. Test a less common chord such as `Ctrl+Alt+F9`.
4. Restart the host from the tray menu (Exit, then relaunch).
5. If `policy.json` exists, verify `hotkey.locked` is not set to `true`.

### Group launches open duplicate windows

The host is spawning new instances while the target app already has one.
1. Edit the affected group's JSON under `%APPDATA%\Newfangled\Elevate\groups\`.
2. Set `launchBehavior` to `reuse` for the offending item.
3. Confirm `launch.singleInstance` is `true` in `settings.json`.
4. Re-run the group from the CLI with `--verbose` to confirm the reuse path in the log.

### Board appears blurry on a secondary monitor

DPI awareness is not applying per monitor after a display change.
1. Exit the host fully from the tray.
2. Verify Windows display scaling for the affected monitor under Settings, Display.
3. Relaunch the host so per-monitor DPI is re-read.
4. If the issue persists, delete `%LOCALAPPDATA%\Newfangled\Elevate\cache\` and restart.

### CLI import rejects a profile

Schema version mismatch or duplicate group names block the merge.
1. Run `elevate-cli.exe --export backup.json` to capture the current profile.
2. Inspect the incoming file for a `schemaVersion` field below the current value.
3. Rename colliding groups or pass `--set merge=overwrite` explicitly.
4. Re-run the import and check exit code `0` before deleting the backup.

## FAQ

### Can I move my groups between a work laptop and a desktop?

Yes. Use `--export` to write a profile JSON, transfer it, and `--import` on the other machine. Group names must be unique per profile, so rename collisions before importing.

### Does Newfangled Elevate store anything outside my user profile?

Only machine-wide default templates and admin policy overrides live under `%PROGRAMDATA%`. All user groups, settings, caches, and logs stay under your `%APPDATA%` and `%LOCALAPPDATA%` folders.

### How do I make a group launch quietly in the background?

Set `startup.startMinimized` to `true` and invoke the group with `--no-tray` from a scheduled task or shortcut. The host will still apply per-item launch behavior, but no board or tray icon will appear.

## Notes

Newfangled Elevate is a product of Newfangled Software. Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. Other application names and paths referenced above belong to their respective vendors and are cited only for configuration and interoperability purposes.