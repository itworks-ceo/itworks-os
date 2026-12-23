# It Works OS: product vision

**A Linux desktop that works out of the box and stays yours.**

It Works OS is an early-stage, free and open-source project for a modular Linux desktop. It aims to give people a coherent graphical environment without asking them to give up Linux software, familiar workflows, or control of their own computer. This document describes the intended product, not a list of features available today. There is no installable release yet.

## Who it is for

- **People new to Linux** who want to find their apps, switch between windows, adjust settings, and recover from mistakes without learning the command line first.
- **Developers and Linux users** who want a calmer daily desktop without losing their terminal, existing tools, or administrative control.
- **People who need a desktop that adapts** to different workflows, input methods, display setups, or accessibility needs.

The same system should work for all three. The default configuration should feel complete; customization should be a choice, not a setup requirement.

## The desktop experience

The shell should make everyday work predictable: launch an app, find an open window, switch workspace, open a file, and change a setting. Controls should have consistent labels and keyboard behavior across the shell. Animations should clarify what moved or opened, never delay input, and respect reduced-motion preferences.

The **dock**, **taskbar**, and **sidebar** are proposed shell modules, not three mandatory layers. The dock is for launchers and pinned apps. The taskbar is for running windows, workspace switching, and system status. The sidebar is for optional, glanceable shortcuts and information. Modules should be independently enabled, arranged, and reset; the default layout should avoid duplicated controls. Essential actions must remain available from the keyboard if a module is hidden.

Accessibility belongs in the first prototype, not a later polish pass. Keyboard-only navigation, visible focus, accessible names, readable contrast, text scaling, and reduced motion are initial design requirements. Screen-reader interoperability and multi-display behavior need to be verified on working builds before any broad claims are made.

## Install Linux software your way

Use established Linux installation methods rather than forcing users through a single proprietary channel. The project will evaluate the base distribution's package manager and complementary formats such as Flatpak. A future graphical installer should make the source, availability, and relevant permissions visible; terminal-based installation must remain possible. Free and open-source Linux applications should be easy to find and install, and existing applications should remain usable where the base and graphics stack support them.

It Works OS will not promise that all Linux packages, proprietary drivers, hardware, or non-Linux applications will work. A supported-hardware and application matrix should come from reproducible tests.

## Optional AI personalization

The desktop must work fully without an AI service. An optional, separately configured feature may turn requests such as “put pinned apps on the left” or “make the desktop easier to read” into bounded changes to shell settings. Users would see what changes before applying them and have a way to undo the changes or restore the default layout.

Proposed safeguards: disabled until the user opts in; a constrained settings schema rather than arbitrary shell execution; no access to files, credentials, or application content by default; and no remote data transfer without explicit configuration and disclosure. AI may suggest appearance or layout changes; it should not install software, modify system security, or perform privileged actions as part of personalization. The choice of local or remote implementation is still open.

## How we will know it works

1. **First-run usability:** a new tester can launch software, switch windows, locate settings, and recover a changed layout without help.
2. **Performance:** a reproducible test on named hardware reports input-to-display latency, frame pacing, and resource use. Measure first; set targets from the baseline.
3. **Compatibility:** smoke tests cover representative desktop apps, keyboard layouts, suspend/resume, and single- and multi-display use. Report what is verified and what failed.
4. **Accessibility:** test common flows with keyboard-only input, increased text sizes, reduced motion, and available assistive technology.
5. **Reproducibility:** another contributor can reproduce the developer environment and eventually build the experimental image from documented inputs.

## Development direction

Build on the Linux kernel and established desktop standards. Evaluate the base distribution, Wayland compositor strategy, toolchain, and dependency choices through small prototypes before committing. The first milestone is a minimal daily workflow in a reproducible developer environment, not a distribution ready for general use. A bootable developer image comes after the core workflows are testable.

See [Architecture](ARCHITECTURE.md), [Roadmap](ROADMAP.md), and [Contributing](CONTRIBUTING.md).
