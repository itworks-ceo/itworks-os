# It Works OS

**A desktop that just works. Your desktop, your way.**

It Works OS is an early-stage, free and open-source Linux-based desktop operating system project. We aim to combine the freedom and compatibility of Linux with a smooth, coherent, accessible desktop experience that adapts to each person.

## Vision

- **Designed for people:** a responsive graphical environment, consistent interactions, thoughtful defaults and smooth animations.
- **Personal by design:** modular components let users choose a dock, application launcher, sidebar, panel, workspaces, or a custom layout without rebuilding the system.
- **Agent-ready:** optional AI coding agents can propose both configuration changes and new or rewritten desktop modules, through an isolated build, test, preview, approval, and rollback workflow rather than direct edits to the running system.
- **Safe customization:** validated declarative configuration, previews, reversible changes, permission boundaries, and a reliable reset to defaults.
- **Security by design:** a protected system foundation, application isolation, authenticated updates, explicit privilege boundaries, and recovery are core design goals. Security claims must be backed by testing.
- **Linux freedom:** existing Linux applications and workflows remain available, and users control their own machines.

## Desktop concepts

The same operating system, different experiences. These are illustrative design proposals, not screenshots of a released OS.

### Three different desktop experiences

[![Dock layout](01-dock.png)](DESIGN.md#01--dock)

**01. Dock layout.** A centered dock keeps frequently used applications close while leaving the workspace clear. The user can reposition or replace it as needed.

[![Launcher layout](02-launcher.png)](DESIGN.md#02--launcher-and-taskbar)

**02. Launcher and taskbar.** A familiar application menu and taskbar provide fast access to installed applications and open windows, using the same system foundation.

[![Sidebar layout](03-sidebar.png)](DESIGN.md#03--sidebar)

**03. Sidebar layout.** A persistent sidebar offers quick access to applications and workspaces. Users can choose the arrangement that suits their workflow.

### Agent-driven change, with a protected foundation

[![Agent-driven personalization](04-agent-personalization.png)](DESIGN.md#04--agent-driven-personalization)

**04. Agent-driven personalization.** An optional AI agent can write or rewrite desktop modules in an isolated workspace. Changes are built, tested and previewed before approval and activation; the known-good version is retained for recovery.

[![Protected modular architecture](05-architecture-security.png)](DESIGN.md#05--trust-boundaries)

**05. Protected modular architecture.** The flexible desktop is separated from application isolation, system services, kernel and boot integrity. Personalization does not implicitly grant administrative access; the proposed boundaries require verification.

Explore the [complete set of five concept illustrations](DESIGN.md).

## Architecture direction

- Linux kernel and an established userspace foundation.
- A Wayland-compatible graphical stack with a modular compositor, window management, and desktop shell.
- A versioned desktop configuration model with a documented API, validation and rollback for both graphical tools and AI agents.
- Reproducible builds, accessibility, and measurable performance and stability.

## Design and development documents

- [Development history and public phase](DEVELOPMENT-HISTORY.md)
- [Product vision](PRODUCT-VISION.md)
- [Architecture](ARCHITECTURE.md)
- [Security by design](SECURITY-ARCHITECTURE.md)
- [Agent-driven desktop engineering](AGENT-EXTENSIBILITY.md)
- [Roadmap and acceptance gates](ROADMAP.md)
- [Desktop concepts and experience](DESIGN.md)
- [Verification strategy](TEST-STRATEGY.md)
- [Contribution guide](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Roadmap

- [ ] Evaluate the base system and graphics stack.
- [ ] Build a minimal desktop and compositor prototype.
- [ ] Implement modular desktop components and safe configuration transactions.
- [ ] Add documented, permission-scoped agent integration and rollback tests.
- [ ] Create a reproducible bootable developer image.
- [ ] Publish the first developer preview and invite contributors.

## Project status

The project grew out of earlier private exploration and experimentation with Linux desktop customization over the preceding months. Earlier private work included exploration of the Linux kernel and application adaptation across Debian, Ubuntu, Linux Mint and other Linux environments. This repository marks the start of public development and records the design direction, open engineering questions and planned milestones. The custom desktop environment and bootable distribution are not implemented yet; the roadmap describes intended work, not released features.

## Contributing

Development and documentation are in English. Contributions, design discussion, and constructive feedback are welcome.

## License

Original project code is licensed under GPL-3.0. Linux and other upstream components retain their respective licenses.
