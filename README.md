# It Works OS

**A desktop that just works. Your desktop, your way.**

It Works OS is an early-stage, free and open-source Linux-based desktop operating system project. We aim to combine the freedom and compatibility of Linux with a smooth, coherent, accessible desktop experience that adapts to each person.

## Vision

- **Designed for people:** a responsive graphical environment, consistent interactions, thoughtful defaults and smooth animations.
- **Personal by design:** modular components let users choose a dock, application launcher, sidebar, panel, workspaces, or a custom layout without rebuilding the system.
- **Agent-ready:** documented configuration tools and APIs will enable an optional AI assistant of the user's choice to customize the desktop without modifying critical system files.
- **Safe customization:** validated declarative configuration, previews, reversible changes, permission boundaries, and a reliable reset to defaults.
- **Linux freedom:** existing Linux applications and workflows remain available, and users control their own machines.

## Architecture direction

- Linux kernel and an established userspace foundation.
- A Wayland-compatible graphical stack with a modular compositor, window management, and desktop shell.
- A versioned desktop configuration model with a documented API, validation and rollback for both graphical tools and AI agents.
- Reproducible builds, accessibility, and measurable performance and stability.

## Roadmap

- [ ] Evaluate the base system and graphics stack.
- [ ] Build a minimal desktop and compositor prototype.
- [ ] Implement modular desktop components and safe configuration transactions.
- [ ] Add documented, permission-scoped agent integration and rollback tests.
- [ ] Create a reproducible bootable developer image.
- [ ] Publish the first developer preview and invite contributors.

## Project status

This is the initial design and planning stage. The custom desktop environment and bootable distribution are not implemented yet. The roadmap describes intended work, not released features.

## Contributing

Development and documentation are in English. Contributions, design discussion, and constructive feedback are welcome.

## License

Original project code is licensed under GPL-3.0. Linux and other upstream components retain their respective licenses.
