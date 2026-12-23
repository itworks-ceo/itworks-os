# Security by Design

**Status:** proposed architecture. The project is at the design stage; these are goals and verification criteria, not claims of protection comparable to any existing OS.

## Security philosophy

It Works OS will make security a foundational property of the desktop, rather than an optional extension. The goal is a system that is difficult to compromise, limits damage when an application is compromised, and enables reliable recovery. The rise of automated vulnerability discovery and AI-assisted attacks motivates continuously tested, defense-in-depth design.

Security and flexibility must coexist. Users should retain their freedom to install software and customize their machines. Privileged operations must remain explicit, comprehensible, and reversible where feasible. The desktop should make safe choices easy without granting invisible privileges.

## Threat model

In scope for the initial design:
- Malicious or compromised desktop applications, untrusted files, and hostile websites.
- Compromised extensions, packages, update channels, or dependencies.
- Unauthorized user-space privilege escalation, cross-app data access, and unapproved persistence.
- Untrusted or compromised AI assistants, including hostile instructions in content processed by an assistant.
- Loss or theft of a device, accidental corruption, or interrupted updates.

Physical attacks on trusted hardware, malicious firmware and kernel vulnerabilities require separate platform-specific analysis; no blanket protection is promised.

## Proposed security architecture

| Layer | Design goal |
|---|---|
| Boot integrity | Evaluate Secure Boot, authenticated boot components, and integrity verification of the system image. |
| System integrity | Minimize mutable system paths, separate user settings from system code, and evaluate verified read-only system images. |
| Software updates | Signed release metadata and artifacts; atomic staged updates, a verified recovery path, and rollback with downgrade protection. |
| Application isolation | Default application confinement, least privilege, scoped access to files, microphone, camera, and sensitive interfaces through permissions and portals. |
| Data protection | Full-disk encryption on supported hardware, protected credential storage, and clear account and session boundaries. |
| AI integration | A capability-scoped, authenticated configuration interface; preview, validation, explicit consent for elevated changes, transaction logging, and rollback. |
| Supply chain | Dependency inventory, reproducible build objectives, SBOMs, signed releases, vulnerability management, and review of privileged changes. |
| Recovery | Known-good system boot and desktop recovery, accessible backups, and auditable reset mechanisms. |

Linux security modules and kernel mechanisms are implementation candidates; exact policy and supported hardware will be determined in RFCs. Evaluate existing technologies rather than introduce custom cryptographic protocols.

## Agent threat containment

Agents are optional and interchangeable. An assistant is not the operating system's root account. A user's choice to ask an assistant to personalize the desktop is not a blanket grant of file, credential, device, package-installation or administrative access.

Proposed flow:

1. Agent requests a typed change, such as switching the desktop from a dock to a sidebar.
2. A local configuration service validates its schema, current revision and capability.
3. The desktop renders a preview showing affected settings.
4. User applies the change or rejects it; more consequential changes require explicit confirmation.
5. The service applies the authorized transaction atomically and records a minimal local receipt.
6. A failed or unwanted transaction restores the previous working configuration.

System updates, security policy, authentication, encryption and permissions are separate trust boundaries. Desktop personalization must not implicitly weaken them.

## Verification before public releases

- Negative tests for unauthorized capability requests, suspicious configuration input, and cross-application access.
- Fault-injection tests for broken configuration files, interrupted writes and failed updates.
- Review and test the permission model against realistic user workflows and hostile content.
- Verify updates and recovery using known-good signed artifacts; test availability and downgrade behavior.
- Static analysis, dependency scanning, fuzzing of untrusted parsers where practical, and independent review of security-critical paths.
- Publish transparent release notes and a coordinated vulnerability disclosure policy. Establish a verified contact before accepting reports.

Passing individual tests is not evidence of overall security. We will document supported scenarios, known limitations, and outstanding findings.

## Technical references for evaluation

- [Linux dm-verity](https://docs.kernel.org/admin-guide/device-mapper/verity.html)
- [Flatpak sandbox permissions and portals](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
- [systemd-sysupdate](https://www.freedesktop.org/software/systemd/man/258/systemd-sysupdate.html)

## Generated module changes

Agent-written code must never be installed straight into the running system. Build and test candidates in restricted workspaces; verify capabilities and dependencies, preview with synthetic data, require explicit activation approval, retain a previous working version, and preserve independent recovery controls. See [Agent-driven desktop engineering](AGENT-EXTENSIBILITY.md).
