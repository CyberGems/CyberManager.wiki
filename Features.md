# Features

CyberManager includes resource heatmaps, real-time sparklines, theming, system tray integration, global hotkeys, search history, and a heavy-process filter.

---

## Compact Mode

Compact mode provides a dense live process monitor for keeping an eye on resource usage while working in other applications.

- Shows friendly process names, CPU, RAM, PID, and process badges
- Includes CPU/RAM tooltips and resource heatmaps
- Supports pinning, context actions, search, recent-search history, and column resizing
- Shares the heavy-process filter and process selection behavior with Full mode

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
- Sparklines update at the configured refresh interval
- Zero additional overhead; metrics are collected alongside process data
- 60-sample history provides ~48 seconds of visible trend at default 800ms interval

---

## System Information Window

A dedicated **System Information** window provides deep hardware and performance metrics across four tabs.

### Opening
Click the **System Information** button in the main window toolbar.

### Summary Tab
- CPU and RAM sparkline graphs (large view)
- System totals: handles, threads, process count
- CPU breakdown: total, kernel, user
- Memory: in-use, available, total (GB)
- Hardware topology: cores, sockets, logical processors
- CPU model name and RAM capacity subtitle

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

### I/O History Tab
- Process count, thread count, handle count
- Paged and non-paged kernel pool (MB)

### Features
- Real-time updates at the configured refresh interval
- Bilingual (English / Spanish)
- Modal dialog with frameless modern styling and neon accents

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
| **CyberManager** | Obsidian & Soft Cyan (default) |
| **Dark** | Charcoal & Indigo |
| **Light** | Slate & Royal Blue |

### Theme Features
- Dynamic resource theming
- Custom accent colors
- Animated toggle switches
- Frameless window with DWM rounded corners
- Mica/Acrylic background effects

---

## System Tray

### Tray Icon
The system tray icon shows:
- Application icon
- Context menu on right-click
- Minimize/restore on click

### Context Menu
| Action | Description |
|---|---|
| **Show/Hide** | Toggle main window |
| **Settings** | Open settings |
| **About** | Show about dialog |
| **Exit** | Close CyberManager |

### Minimize to Tray
- **Send to tray when minimizing** is disabled by default, so minimizing keeps a taskbar button unless enabled
- **Send to tray when closing** is enabled by default, so closing hides the app in the tray instead of exiting
- The two behaviors can be configured independently in Settings
- Access the hidden window through the tray icon or global hotkey

---

## Global Hotkey

### Default Hotkey
Press `Alt+Shift+M` to toggle CyberManager from any application.

### Customizing
1. Go to Settings → General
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
- Toggle in Settings → General
- Useful for monitoring while working
- Toggle off for normal window behavior

---

## Auto-Update

### How It Works
1. CyberManager checks GitHub Releases on startup
2. When an update is available, a notification appears
3. Download with progress bar
4. Installer launches when complete

### Update Settings
| Setting | Description |
|---|---|
| **Auto-check** | Enable/disable update checking |

### Manual Update
1. Go to Settings → About → **Check for Updates**
2. Or: Download latest installer from releases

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
