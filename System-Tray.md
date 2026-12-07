**English** · [Español](System-Tray-es)

# System Tray

CyberManager keeps monitoring from the notification area, and its tray menu is a native Windows context menu rendered with the app's own tray styles so it stays readable over the desktop.

---

## Tray Icon

| Action | Result |
|---|---|
| **Left click** | Shows the main window when hidden and minimizes it when visible. |
| **Right click** | Opens the tray menu described below. |

The icon is registered with the Windows notification area and is restored automatically if Explorer restarts.

The icon tooltip follows the suite format: it shows `CyberManager · Alt+Shift+M` with the global hotkey, or just `CyberManager` when no hotkey is set. While an update is available, the tooltip switches to the localized update notice with the new version instead of the hotkey. The version itself stays in the menu header.

---

## Menu

| Item | Action |
|---|---|
| **Header** | `CyberManager <version>` with the app icon, in the accent colour. Clicking it opens the About view. |
| **Update notice** | Only appears when the last completed check found a newer release. It uses the accent colour and opens the update check. |
| **Show** / **Hide** | Toggles the main window. The global hotkey is shown next to it. |
| **System Information...** | Opens the System Information tab. Shortcut: `Ctrl+I`. |
| **Refresh Processes** | Reloads the process list immediately. Shortcut: `F5`. |
| **Floating Widget** | Row with an on/off switch that shows or hides the floating metrics widget. The widget hotkey is shown next to it. The menu stays open after flipping the switch, so the new state is visible and you can flip it back without reopening the menu. |
| **Settings...** | Opens settings. |
| **Help** | Opens the help submenu described below. |
| **More apps from CyberGems** | Lists the other suite apps with their icons. Hidden when suite recommendations are turned off. |
| **Exit** | Closes CyberManager, in the danger colour. |

### Help submenu

| Item | Action |
|---|---|
| **Help** | Opens the CyberManager wiki. |
| **Frequently Asked Questions** | Opens the wiki FAQ. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About CyberManager...** | Opens the About view (it is a tab, not a dialog). |
| **Check for Update...** | Looks for a new release on demand. |

---

## Minimize to Tray

- **Send to notification area when minimizing** is off by default, so minimizing keeps a taskbar button.
- **Send to notification area when closing** is on by default, so closing hides the app in the tray instead of exiting.
- The two behaviours are configured independently in Settings.
- Closing asks whether to minimize or exit; the answer can be remembered, and then later closes follow it without asking.
- Startup registration with `--minimized` starts the app directly in the tray.

---

## Related Pages

- [Settings](Settings) for the tray behaviour, hotkeys and start options.
- [Features](Features) for the surrounding window behaviour.
- [Keyboard Shortcuts](Keyboard-Shortcuts) for `Ctrl+I`, `F5` and the global hotkey.
