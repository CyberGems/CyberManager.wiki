**English** · [Español](Features-es)

# Features

CyberManager includes resource heatmaps, real-time sparklines, theming, system tray integration, global hotkeys, search history, batch process control, and a heavy-process filter.

## Process Categories, Lifecycle Tracking and Modern Context Menu

- **Category Filters**: Filter processes instantly by role using chip buttons in Full mode (**All**, **Applications**, **Background**) or via the dedicated dropdown filter in Compact mode.
- **User Name Inspection**: Display the user account owning each process with the optional User name column, supported by user-based search and filtering.
- **Status & Lifecycle Animations**: Track process state with the dedicated Status column ("Running", "Suspended", "Exited"), accompanied by smooth animated crimson fade highlights on process termination and emerald fade highlights on new process arrival.
- **Glassmorphic Context Menu**: Right-click context menu features native Windows Acrylic blur, refined translucency, centered hairline dividers, and an ergonomic hierarchy with **End Task** directly under the cursor and **Process properties** at the bottom.

## Run New Task and disk monitoring

- Open **Run New Task** from the plus button in either process toolbar or with `Ctrl+N`. Programs, arguments, folders, documents, URLs, a file picker, and optional administrator privileges are supported. The latest 20 accepted commands can be reused or removed. See [Run New Task](Run-New-Task).
- Open **Performance, Disks** with `Ctrl+4` or an activity LED. Choose all physical disks combined or one disk, with 500 ms read/write and utilization histories, latency, queues, and session totals. See [System Information](System-Information#disks-tab).
- Title-bar controls and branding expose shortcuts in badges. `Alt+M` opens More on its first item for arrow-key navigation.
- Settings uses more of the default window width and larger text. About shows the result of an update check, and the floating notice lists the installed and available versions.

---

## Batch Process Control

Select several processes and act on them together, the way Windows Explorer handles files.

- **Ctrl+click** adds or removes a single row, **Shift+click** selects a range, and dragging over rows draws a rubber-band selection
- The action bar shows the selection count and an **End selected ({n})** button; `Delete` ends the whole batch
- Selecting a group parent expands the batch to every instance of that application
- A single confirmation reports the total number of instances to be ended
- Right-clicking inside the selection keeps the batch instead of collapsing it to one row
- Actions that only apply to one process (Properties, restart, suspend, resume, priority, copy path, open folder, search online) are disabled while a batch is selected

---

## Process Restart

Restarting relaunches a process from its executable path:

- The replacement is started first, and the original is terminated only once the relaunch succeeds
- Packaged apps (UWP / Microsoft Store) are refused with a clear message, because their image cannot be relaunched from the protected WindowsApps folder
- Available from the context menu and the toolbars in both full and compact modes

---

## Pause Monitoring

Pause monitoring holds the process list snapshot while keeping the rest of the interface live:

- The list keeps its last snapshot, so you can inspect rows that would otherwise disappear or reorder
- CPU and RAM sampling continues, so the gauges, totals, and sparklines keep updating
- The toolbar button shows a play icon and an accent highlight while paused, and the footer reports that monitoring is paused
- Toggle it with `Ctrl+P`

---

## Startup Tab

The Startup tab lists every sign-in entry from the registry and startup folders in one place, with the selected row highlighted.

- **Enable / Disable**: toggle an entry with a confirmation step. The original registry value is copied to `%LOCALAPPDATA%\CyberManager\startup-approvals-backup.log` before the change; if the backup fails, the change is aborted.
- **Per-user semantics**: HKLM entries are enabled and disabled by writing the user's own `StartupApproved` key under HKCU, the same approach Task Manager uses.
- **Out of scope on purpose**: deleting a system entry for all users or clearing its `Run` key is not offered from the tab.

---

## Compact Mode

Compact mode provides a dense live process monitor for keeping an eye on resource usage while working in other applications.

- Shows friendly process names, CPU, RAM, PID, and process badges
- Includes CPU/RAM tooltips and resource heatmaps
- Supports pinning, context actions, search, recent-search history, and column resizing
- Includes the pause detection control, the More menu, and the column visibility menu
- Includes the row text size zoom slider in the footer, shared with Full mode
- Shares the heavy-process filter, batch selection, and remembered sorting with Full mode

---

## Floating Metrics Widget

Keep CPU and RAM visible in a separate window while the main process list is minimized or behind other applications.

- Open or close the widget with the global **Alt+Shift+F1** shortcut or the floating-widget control in the main toolbar
- The same on/off switch appears in the tray menu and in the CPU and RAM card menus, so the widget state reads the same everywhere it is toggled
- Drag it by its body to position it, or enable **Always on top** to keep it above other windows
- The widget shows live CPU and RAM readings with history graphs; CPU history separates user and kernel time
- The **More** button in the widget header opens the same menu as a right click on the widget, so every action is one click away
- **Compact mode** swaps the elongated sparklines for one usage ring per metric, keeping the values visible in a smaller footprint. Toggle it from the More menu or with a double click on the widget
- Each display remembers its own layout. A screen you never configured inherits the layout chosen on another screen of the same resolution, and the swapped panel fades in briefly to confirm the change
- Its disk LED shows reads in green, writes in red, and both in amber. Click it or press `Ctrl+4` to restore the main window and open disk performance
- Hover over a metric for details: CPU model and user/kernel percentages, or RAM in-use, available, and total values
- The window position is remembered and kept within an available monitor after display changes

---

## Persistent Update Notices

When a newer release is available, the floating notice remains accessible from the title bar in Full or Compact mode and from the notification-area menu. Reopen it at any time to see download progress or act on the ready package.

---

## Live Sparklines

The main window footer displays **real-time CPU and RAM sparkline graphs** alongside the process count and totals.

### CPU Sparkline
- Shows total CPU usage history (60-sample rolling window)
- Overlays kernel time in a secondary color
- Displays current CPU percentage as text label

### RAM Sparkline
- Shows memory load percentage history (60-sample rolling window)
- Displays current used RAM in GB as text label

### Performance
- Metrics are sampled at the configured refresh interval; graphs move smoothly between those real samples without collecting extra data
- Cached graph drawings share an animation clock; animation pauses when graphs are hidden or their host windows are minimized, and respects Windows animation settings
- 60-sample history provides ~48 seconds of visible trend at default 800ms interval

---

## Performance View

The **Performance** view provides hardware and performance metrics across Summary, CPU, Memory, System Activity, and Disks tabs, with histories that move smoothly between samples.

### Opening
Select **Performance** in the main navigation, or use `Ctrl+2`.

### Summary Tab
- CPU and RAM sparkline graphs (large view)
- GPU card with model, dedicated VRAM, usage percentage and an engine bar
- Shared hardware overview beside the sub-tabs, with CPU model and RAM capacity
- System totals: handles, threads, process count
- CPU breakdown: total, kernel, user
- Memory: in-use, available, total (GB)
- Hardware topology: cores, sockets, logical processors

The GPU card reads cached DXGI identities and samples only while the Summary tab is visible. Optional GPU columns can be enabled in Settings and are saved with the other list preferences.

### CPU Tab
- Full-width CPU history sparkline
- CPU model name, core count, logical processor count
- Real-time total, kernel, and user percentages

### Memory Tab
- Full-width memory history sparkline
- Detailed memory breakdown:
  - Total, in-use, available (GB)
  - Commit charge: current, limit, peak (GB)
  - Kernel memory: paged pool, non-paged pool (MB)
  - Handle count

### System Activity Tab
- Process count, thread count, handle count
- Paged and non-paged kernel pool (MB)

### Features
- **Disks** offers combined or per-physical-disk utilization, read/write histories, transfer rates, latency, queue length, and session byte totals
- CPU and memory follow the configured refresh interval; disk samples arrive independently every 500 ms
- Ships in six languages: English, Spanish, German, French, Italian and Brazilian Portuguese
- Integrated into the main window with frameless styling and theme colors

---

## Resource Heatmap

### What It Is
Adaptive thermal tinting shows resource usage at a glance:
- **CPU** — Color intensity based on CPU usage
- **RAM** — Color intensity based on memory usage
- Similar to Windows Task Manager visualization

### Heatmap Colors
| Usage | Color |
|---|---|
| **Low** | Cool (green/blue) |
| **Medium** | Warm (yellow/orange) |
| **High** | Hot (red) |

### Configuration
- Toggle heatmap on/off in Settings
- Adjust color intensity
- Per-column heatmap (CPU, RAM)

---

## Themes

### Available Themes
| Theme | Description |
|---|---|
| **CyberManager** | Obsidian dark face with a neon cyan signature (default) |
| **Gray** | Neutral charcoal face |
| **Light** | Cyan-tinted slate, never pure white |

### Theme Features
- One **Appearance** card in Settings holds the three theme previews and ten accent tint swatches
- Accent tints: Cyan (default), Blue, Violet, Pink, Rose, Red, Coral, Amber, Green and Silver
- Theme previews follow the selected accent tint; Silver gives a neutral gray accent and Red uses a deep fill with a white label
- Dynamic resource theming with instant switching, no restart
- Animated toggle switches
- Opaque frameless window with DWM rounded corners and acrylic context menus and popups

---

## System Tray

See [System Tray](System-Tray) for the tray icon, the full menu and the help submenu.

Minimizing and closing behaviours are described in [Settings](Settings).

---

## Global Hotkey

### Default Hotkey
Press `Alt+Shift+M` to toggle CyberManager from any application.

### Customizing
1. Go to Settings → General & Appearance
2. Click the hotkey field
3. Press your desired key combination
4. The shortcut updates immediately, or use the reset and clear controls

### Requirements
- Must include at least one modifier
- Cannot conflict with system shortcuts

---

## Always on Top

### Pin Window
Keep CyberManager visible above other windows:
- Toggle in Settings → General & Appearance
- Useful for monitoring while working
- Toggle off for normal window behavior

The floating widget keeps its own pin. While it is pinned, the widget returns to the front if another application's always-on-top window covers it for more than a few seconds. Short-lived overlays (notifications, tray menus, capture tools) still appear on top, and CyberManager's own dialogs are never pushed behind.

---

## Auto-Update

### How It Works
1. The floating notice shows the release highlights with **View on GitHub**, **Skip version**, **Later**, and **Update now**. **Update now** starts the download.
2. The notice shows progress and offers **Cancel download** and **Download in background**.
3. When the package is ready, choose **Later** or **Restart to update**. If the downloaded package is a ZIP, choose **Open download folder** to find it.

### Update Settings
| Setting | Description |
|---|---|
| **Update notifications** | Check GitHub Releases on startup when enabled |

### Manual Update
1. In **About**, select **Check now**. About displays the result and opens the floating notice if an update is available.
2. You can also download an installer from the [latest release](https://github.com/CyberGems/CyberManager/releases/latest).

---

## Window Management

### Position Memory
- Window position saved on close
- Remembers monitor placement
- Maximized state remembered

### Multi-Monitor
- Choose target monitor in Settings
- Window opens on selected display
- Follow-cursor option

### High DPI
- PerMonitorV2 DPI awareness
- Crisp rendering on high-DPI displays
- Automatic scaling
