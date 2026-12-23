# Desktop experience and design direction

These five concept illustrations are **design proposals, not screenshots of a working release**. The common desktop foundation supports different layouts without changing the operating system underneath.

## Three reference layouts

### 01 — Dock
![Dock layout](01-dock.png)

A centered dock provides quick app access while keeping the workspace open. Preserve keyboard navigation, predictable focus, multi-monitor behavior, and the option to hide the dock.

### 02 — Launcher and taskbar
![Launcher layout](02-launcher.png)

A traditional launcher and taskbar offer familiar access to installed apps, running windows, and system functions.

### 03 — Sidebar
![Sidebar layout](03-sidebar.png)

A persistent left-hand navigation surface can prioritize applications and workspaces. The user can choose and change the layout without changing applications or losing documents.

## 04 — Agent-driven personalization
![Agent-driven personalization](04-agent-personalization.png)

The agent changes the desktop at two levels: declarative configuration and new or rewritten modular source components. Build and validation run in a restricted workspace; the candidate is previewed, explicitly approved, and activated through a versioned mechanism. Retain a known-good version and an independent recovery route.

## 05 — Trust boundaries
![Protected modular architecture](05-architecture-security.png)

Desktop personalization does not receive implicit access to the Linux kernel, authentication data, boot chain, or trusted update service. Security-critical system changes follow a separate engineering process. The diagram describes intended boundaries; they must be implemented and tested.

## Interaction and visual principles

- Consistent spacing, typography, controls, focus, and animation across layouts.
- Responsive transitions that do not delay input, with reduced-motion preferences.
- Keyboard and assistive technology support from the first prototype.
- User-controlled design, not mandatory AI: manual editing and offline operation remain first-class.
- Preview changes before activation; expose consequences and provide reliable recovery.
