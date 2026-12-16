**English** · [Español](Services-es)

# Windows Services

The Services tab lists local user-mode services available to the current account. Each row shows the display name, internal name, state, PID and startup type. Selecting a row reads the executable, account and dependencies, and Windows supplies service names and descriptions in its installed language.

## Browsing services

- Search display names, internal names and descriptions, or enter an exact PID.
- Filter running, stopped, paused or changing services.
- Refresh immediately with `F5`. `Ctrl+F` or `Ctrl+E` focuses the search box.
- Use **Go to process** to find the host process. The single-process context menu opens Services filtered to that PID, and **Show all** removes the filter.
- **More options** includes **Open Windows Services** and **Search online** for the selected service.

## Control actions

- Start, stop and restart require confirmation and always show Cancel. Pending states and errors are never reported as success.
- If Windows denies permission, CyberManager offers one administrator prompt for that action. The main application stays at its existing privilege level.
- Only actions allowed by the current state are enabled. Disabled services cannot be started here, and services that do not accept stop cannot be stopped or restarted.
- Active dependent services block stop and restart. Their names are shown, and CyberManager does not stop them automatically.
- A state wait lasts up to 30 seconds. A timeout means the request may still be in progress, so inspect the actual state before retrying.

## Refresh and cost

Services refresh every two seconds while the tab is visible. Switching tabs, entering compact mode, minimizing or hiding the window stops periodic sampling. Existing rows are kept and only changed cell values are updated.

Configuration and descriptions are cached for one minute. Selecting a row reads its executable, account and dependencies again.

A controlled comparison on 2026-12-15 with 311 services measured +0.15 percentage points of whole-machine CPU and +1.80 MiB of resident memory for the two-second sample over a frozen table. The method and limits are in the repository's [services guide](https://github.com/CyberGems/CyberManager/blob/main/docs/services.md).

## Limits

- Drivers, remote computers and bulk service actions are outside this version.
- Startup-type changes are not available here.
- A process can host several services. CyberManager links to that process instead of attributing all of its CPU or memory to each service.
- Requests already accepted by Windows continue when the tab is hidden. Hiding the tab stops monitoring, not an accepted operation.

## Related

- [Process Management](Process-Management)
- [System Information](System-Information)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
