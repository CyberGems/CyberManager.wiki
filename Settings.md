**English** · [Español](Settings-es)

# Settings

CyberManager provides extensive configuration options accessible through the Settings window.

Open **Configuration** from the main tabs, `Ctrl+3`, or `Ctrl+,`. Its content uses the available width and larger text at the default window size. About is available through branding or `F1`, with update controls and links in a compact dialog.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Language** | English / Spanish |
| **Application theme** | CyberManager / Gray / Light |
| **Global hotkey** | Editable toggle shortcut (default: Alt+Shift+M) |
| **Always on top** | Pin window above others |
| **Send to tray when minimizing** | Hide from the taskbar when minimizing, disabled by default |
| **Send to tray when closing** | Send the app to the tray when closing, enabled by default |
| **Start with Windows** | Auto-launch at sign-in |
| **Start minimized** | Start in system tray |
| **Auto-check updates** | Check for updates on startup |
| **Restore factory settings** | Reset all configurable preferences |

---

### Display
| Setting | Description |
|---|---|
| **Refresh interval** | Process refresh rate (ms) — also controls sparkline and system metrics update rate |
| **Group processes** | Group by application |
| **Show suspended** | Display suspended processes |
| **Row font size** | Grid font size |

Disk monitoring has its own fixed 500 ms interval and does not change with this setting.

---

### Process list
| Setting | Description |
|---|---|
| **Hide system processes** | Filter out Windows system processes while keeping the desktop shell visible |

The same toggle is available in the main window footer, and the two stay in sync.

---

### Window
| Setting | Description |
|---|---|
| **Window position** | Saved left/top |
| **Window size** | Saved width/height |
| **Maximized** | Window maximized state |
| **Monitor** | Target display |

A window whose saved position no longer falls on any monitor is recentered instead of opening off-screen.

---

### Remembered state

CyberManager stores more than the options above, so the grid comes back the way you left it:

| State | Description |
|---|---|
| **Sort column and direction** | The last sorted column and order are restored on startup |
| **Hidden columns** | Columns hidden from the header menu stay hidden |
| **Search history** | The 10 most recent non-empty searches |
| **Task history** | The last 20 successful open requests, removable individually or together from Run New Task |
| **Suppressed confirmations** | Choices you asked the app to remember, such as the close action |

---

## Configuration File

### Location
```
%LOCALAPPDATA%\CyberManager\settings.json
```

An older per-machine file at `%ProgramData%\CyberManager\settings.json` is still read as a fallback when the per-user file does not exist yet.

### Manual Editing
1. Close CyberManager
2. Edit the JSON file
3. Restart CyberManager

---

## Closing the Window

Closing the window (the X button, `Alt+F4`, or the compact close button) asks whether to minimize to the notification area or exit completely. Both options can remember the decision, and a remembered choice skips the dialog on later closes. Press `Enter` for minimize to tray, `Space` to exit, or `Escape` to cancel.

---

## Reset Settings

### Reset to Defaults
1. Go to Settings
2. Click **Reset to Defaults**
3. Confirm the reset if prompted

The reset restores themes, window state, tray behavior, search and task histories, confirmation choices, hidden columns, sorting, and global hotkeys.

> ⚠️ This clears all settings. Export first if needed.
