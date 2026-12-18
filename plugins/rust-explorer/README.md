# WinRust Explorer preview

[![Windows](https://img.shields.io/badge/Windows-x64-blue)](https://github.com/MANICX100/WinRust/releases/tag/v0.8.6-explorer.2)
[![Release](https://img.shields.io/badge/preview-0.8.6--explorer.2-blue)](https://github.com/MANICX100/WinRust/releases/tag/v0.8.6-explorer.2)
[![Upstream CI](https://github.com/Lemxy/WinRust/actions/workflows/build.yml/badge.svg)](https://github.com/Lemxy/WinRust/actions/workflows/build.yml)
[![Rust](https://img.shields.io/badge/Rust-2024-orange)](https://www.rust-lang.org/tools/install)
[![License](https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-green)](Cargo.toml)
[![Downloads](https://img.shields.io/github/downloads/MANICX100/WinRust/total)](https://github.com/MANICX100/WinRust/releases)

Install the standalone preview in PowerShell with [Scoop](https://scoop.sh/).

```powershell
scoop install https://github.com/MANICX100/WinRust/releases/download/v0.8.6-explorer.2/winrust-explorer.json
```

Run `winrust-explorer` twice to open two preview windows. After updating, reopen any older windows before dragging. A destination running a build from before right-button menus were added can move files immediately. The shortcut also opens a separate window. This package leaves your default shell and file associations alone. Remove it with `scoop uninstall winrust-explorer`.

## Right-button drag and drop

Select one or more files or folders, hold the right mouse button, drag into the destination window and release. You can also drop onto a folder, a folder in the navigation pane or another folder tab. Press Escape or choose Cancel to leave everything in place.

| Action | Result |
| --- | --- |
| Move here | Move the selection to the destination. |
| Copy here | Make independent copies. |
| Create shortcut here | Create a Windows `.lnk` shortcut for each item. |
| Create hard link here | Give each file another name on the same volume. Edits through either name change the same data. Requires a filesystem that supports hard links. |
| Create symbolic link here | Point to the original file or folder by its path. Moving the target can break the link. |

Unavailable actions are dimmed. New links receive numbered names if the destination already contains that name. Windows may ask for administrator approval once per batch if it denies permission to create symbolic links. Cancelling the prompt stops the retry. Links created by the elevated helper need to be removed manually. Delete just the link itself, leaving its target intact.

The menu requires filesystem paths. Virtual items and files inside archives are excluded. Other applications control their own drop menus.
