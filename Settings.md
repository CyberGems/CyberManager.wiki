**English** · [Español](Settings-es)

# Settings

Open **Settings** from the main tabs, `Ctrl+3` or `Ctrl+,`. About opens from the branding or `F1`.

The window is organized into four blocks: **General & Appearance**, **Process List**, **Performance & Engine**, and **System & Integration**.

---

## General & Appearance

| Setting | Description |
|---|---|
| **Language** | Español (Spanish) or English |
| **Application Theme** | **CyberManager — Obsidian & Neon Cyan**, **Gray — Charcoal & Indigo** or **Light — Slate & Royal Blue** theme cards; applied instantly without restarting |

---

## Process List

| Setting | Description |
|---|---|
| **Show System Idle Process (PID 0)** | Shows CPU idle time as a row; off by default, like Task Manager |
| **Group processes by application** | Groups multiple instances under an expandable header; on by default |
| **Dim suspended processes** | Draws suspended or power-throttled processes with lower opacity; on by default |
| **Highlight new processes** | Briefly flashes processes that enter the system; on by default |
| **Hide system processes** | Hides Windows kernel tasks, drivers and images inside the Windows folder, leaving your own applications; off by default. The main-window footer toggle controls the same preference |

---

## Performance & Engine

| Setting | Description |
|---|---|
| **Refresh Rate** | **Fast (500 ms)**, **Normal (800 ms — Default)** or **Slow (2000 ms)**. It drives the process grid, sparklines and system metrics |

Disk monitoring keeps its own fixed 500 ms interval and does not follow this setting.

---

## System & Integration

| Setting | Description |
|---|---|
| **Start with Windows** | Launch CyberManager when you sign in; on by default |
| **Send to notification area when minimizing** | Minimizing hides the window from the taskbar and leaves it in the tray; off by default |
| **Send to notification area when closing** | Closing keeps the application running in the tray; on by default |
| **Always on top** | Keeps the CyberManager window above other applications; off by default |
| **Show CyberGems app recommendations** | Shows the CyberGems suite in About and the tray menu; on by default |
| **Global Hotkey** | Click the field and press a combination; **Alt+Shift+M** by default. The reset control restores it and clearing disables it |
| **Floating widget hotkey** | Shows or hides the metrics widget; **Alt+Shift+F1** by default. Installations upgraded from an earlier version move their previous default here automatically |

---

## Remembered state

These values have no control in Settings, but they are saved so the grid returns as you left it:

| State | Description |
|---|---|
| **Sort column and direction** | The last sorted column and order are restored on startup; the default is CPU descending |
| **Hidden columns** | Columns hidden from the header menu stay hidden |
| **Search history** | The 10 most recent non-empty searches |
| **Task history** | The last 20 successful open requests, removable one by one or all at once from Run New Task |
| **Suppressed confirmations** | Choices you asked the app to remember, such as the close action |

---

## Configuration file

```
%LOCALAPPDATA%\CyberManager\settings.json
```

An older per-machine file at `%ProgramData%\CyberManager\settings.json` is read as a fallback while the per-user file does not exist.

To edit it by hand, close CyberManager, change the JSON and start the app again.

---

## Closing the window

Closing the window (the X button, `Alt+F4` or the compact close button) asks whether to minimize to the notification area or exit completely. Both options can remember the decision, and a remembered choice skips the dialog on later closes. Press `Enter` for minimize to tray, `Space` to exit, or `Escape` to cancel.

---

## Reset settings

**Restore factory settings** at the bottom of the window restores the language, theme, refresh rate, process-list toggles, sorting, search and task histories, suppressed confirmations, tray behaviour, window geometry and both global shortcuts. Saved hidden columns are left untouched.

> ⚠️ This clears the configurable preferences. Export first if you need them.
