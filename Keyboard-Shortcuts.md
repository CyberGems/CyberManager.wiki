**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

Complete reference for all CyberManager keyboard shortcuts.

Press **Ctrl+/** or choose **Help > Keyboard shortcuts** in the More menu or the tray menu to open the built-in reference sheet. It groups the fixed shortcuts, resolves your current global hotkeys, and includes a search field; **Esc** clears the query first and closes the sheet on the next press.

![Keyboard shortcuts sheet with grouped shortcuts, global hotkeys and a search field](images/wiki-shortcuts-modal-en.png)

---

**Window shortcuts use one modifier plus a key.** Two-modifier combinations are reserved for the global hotkeys that work from any app, apart from the chords Windows fixes for an action, such as Ctrl+Shift+S for Save As or Ctrl+Shift+Z for Redo. A local action never takes one of those.

## Global Shortcuts

These work from any application:

| Shortcut | Action | Configurable |
|---|---|---|
| **Alt+Shift+M** | Toggle CyberManager | Yes |
| **Alt+Shift+F1** | Show/hide the floating metrics widget | Yes |

---

## Navigation

Navigate the process grid:

| Shortcut | Action |
|---|---|
| **↑ / ↓** | Move the selection one row |
| **Shift+↑ / Shift+↓** | Extend the selection from the anchor |
| **→** | Expand the selected application group |
| **←** | Collapse the group, or jump to the parent |
| **PageUp / PageDown** | Scroll by page |
| **Home / End** | Jump to first / last process |
| **Tab** | Switch between controls |

### Selecting several processes

| Gesture | Action |
|---|---|
| **Ctrl+click** | Add or remove one row from the selection |
| **Shift+click** | Select the range between the anchor and the clicked row |
| **Drag over rows** | Rubber-band selection, like Windows Explorer |
| **Right-click inside the selection** | Keep the batch and open its context menu |

The action bar shows the selection count, and **End selected ({n})** terminates the whole batch from a single confirmation. Actions that only make sense for one process (Properties, restart, suspend, resume, priority, copy path, open folder, search online) are disabled while a batch is selected.

---

## Actions

| Shortcut | Action |
|---|---|
| **Delete** | End the selected process, or the whole selection |
| **Shift+Delete** | End the selected process tree |
| **Ctrl+C** | Copy the selected process path |
| **Ctrl+I** | Copy the selected process information |
| **Ctrl+F** / **Ctrl+E** | Focus the search box |
| **F5** | Refresh the process list |
| **Ctrl+R** | Restart the selected process |
| **Ctrl+P** | Pause or resume process monitoring |
| **Ctrl+N** | Open Run New Task, including recent commands |
| **Ctrl+G** | Toggle process grouping |
| **Ctrl+H** | Toggle hiding system processes |
| **Apps** / **Shift+F10** | Open the context menu |
| **Escape** | Clear search / focus the grid |

---

## Window and Tabs

| Shortcut | Action |
|---|---|
| **Alt+C** | Toggle compact mode |
| **Ctrl+1** | Go to the Processes tab |
| **Ctrl+2** | Go to the Performance tab |
| **Ctrl+3** | Go to the Settings tab |
| **Ctrl+4** | Open Performance, Disks (also works in the floating widget) |
| **Ctrl+5** | Go to the Startup tab |
| **Ctrl+3** or **Ctrl+,** | Open Settings |
| **F1** | Open About, also available from branding |
| **Alt+M** | Open More with the first item focused; continue with arrow keys |
| **Alt+U** | Check for updates or open an available update |
| **Alt+P** | Toggle always on top |
| **Win+Down** | Restore a maximized window, or minimize it when it is already restored (Windows gesture) |
| **Win+Up** | Maximize the window (Windows gesture) |
| **Alt+F4** | Close the app, even when the X is set to minimize to the tray |
| **Ctrl+/** | Open the keyboard shortcuts sheet |

Title-bar controls expose their shortcuts in tooltip badges in both layouts. The Run New Task dialog uses **Enter** to run, **Esc** to cancel, and **Down** from the command field to enter its recent-task list.

---

## Search

| Shortcut | Action |
|---|---|
| **Ctrl+F** / **Ctrl+E** | Focus search input |
| **?** or **/** | Focus search input when it is not already focused |
| **Any typing** | Start searching |
| **Enter** | Commit the search to history |
| **Escape** | Clear search query |

---

## Settings

| Shortcut | Action |
|---|---|
| **Ctrl+F** / **Ctrl+E** | Focus and select the settings search field unless a hotkey recorder owns the keyboard |
| **Escape** | Clear a non-empty settings search query first, or leave Settings when the query is empty |

- The settings search filters every block in place and follows the active interface language. While a hotkey field is recording, it owns **Ctrl+F**, **Ctrl+E** and **Escape**.

---

## Customizing the Global Hotkey

### Requirements
- Must include at least one modifier (Ctrl, Alt, Shift)
- Cannot conflict with system shortcuts
- Some combinations may be reserved

### How to Change
1. Go to Settings → General & Appearance
2. Click the hotkey field
3. Press your desired key combination
4. The shortcut updates immediately. Use the reset control to restore `Alt+Shift+M`, or clear it to disable the global shortcut.
