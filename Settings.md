# Settings

CyberManager provides extensive configuration options accessible through the Settings window.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Language** | English / Spanish |
| **Theme** | CyberManager / Dark / Light |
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

---

### Window
| Setting | Description |
|---|---|
| **Window position** | Saved left/top |
| **Window size** | Saved width/height |
| **Maximized** | Window maximized state |
| **Monitor** | Target display |

---

## Configuration File

### Location
```
%ProgramData%\CyberManager\settings.json
```

### Manual Editing
1. Close CyberManager
2. Edit the JSON file
3. Restart CyberManager

---

## Reset Settings

### Reset to Defaults
1. Go to Settings
2. Click **Reset to Defaults**
3. Confirm the reset if prompted

The reset restores themes, window state, tray behavior, search history, confirmation choices, and the global hotkey.

> ⚠️ This clears all settings. Export first if needed.
