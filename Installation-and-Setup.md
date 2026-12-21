**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberManager, building from source, and running the application.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~100 MB |
| **Runtime** | .NET 10 Desktop Runtime included |
| **Privileges** | Standard user after install (installer may request Administrator) |

## Installation Methods

### Installer (Recommended)
1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberManager/releases/latest)
2. Run the `.exe` installer
3. Follow the setup wizard
4. Launch CyberManager. Opening it again restores the existing window within the same Windows session.

### What the Installer Does
- Installs the application
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Creates an elevated sign-in task when the startup option is selected; the installed app starts minimized

### Portable ZIP
1. Download the portable ZIP from releases
2. Extract to any folder
3. Run `CyberManager.exe`

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberManager installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On the first launch, CyberManager opens a three-step welcome guide:

1. **Welcome**: choose the interface language, one of the three themes and an accent tint
2. **Behavior**: choose the refresh rate (Fast 500 ms, Normal 800 ms or Slow 2000 ms), keep monitoring in the notification area when closing and group processes by application
3. **Ready**: quick tips for the global shortcut (`Alt+Shift+M`), compact mode (`Ctrl+M`), the floating widget (`Alt+Shift+F1`) and the tray controls

Use **Skip** or `Esc` to finish early; existing profiles skip the guide automatically. Every choice can be changed later in Settings. To reopen the guide, use **Settings → General & Appearance → Welcome guide → Show welcome guide**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **.NET 10 SDK** | Latest |

### Build

```powershell
# Build the solution
dotnet build

# Run the application
dotnet run --project src/CyberManager.UI/CyberManager.UI.csproj
```

### Publish

```powershell
# Publish self-contained for x64
dotnet publish src/CyberManager.UI/CyberManager.UI.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
```

### Create Installer
Compile the Inno Setup script:
```powershell
iscc CyberManager.iss
```

---

## Auto-Start

CyberManager can launch automatically when you sign in:

The installer offers **Run CyberManager when Windows starts**, unchecked by default for fresh installs; updates preserve your previous choice. Silent installs do not launch the app.

### Enable/Disable
- **Settings** → General & Appearance → **Start with Windows**
- The scheduled task is named **CyberManager** in Windows Task Scheduler; it uses the highest available privileges

CyberManager uses an elevated scheduled task for startup. If creating the task fails or UAC is declined, the app can fall back to a per-user registry startup entry; that fallback does not guarantee elevation. Enable startup from the installed app and accept UAC when requested to configure the elevated task.

### Start Minimized
- Startup registration passes `--minimized` automatically
- App starts in system tray

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberManager → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- Auto-start entry

### What Is Kept
- Settings (in `%LOCALAPPDATA%\CyberManager`)

> ⚠️ To remove all data, manually delete `%LOCALAPPDATA%\CyberManager` after uninstalling.
