# Architecture proposal

It Works OS is an experimental Linux desktop. The project retains the Linux kernel and its driver ecosystem. The project’s primary contribution is a graphical environment: a modular Wayland compositor and shell, with a configuration interface designed for both people and software. The base distribution, language, compositor framework and packaging system are open decisions. This document describes a target, not a running implementation.

## System boundaries

| Layer | Responsibility | Boundary |
| --- | --- | --- |
| Linux base | Kernel, drivers, devices, networking and upstream system security | Use maintained upstream components. Own only the patches and packaging we can sustain. |
| Wayland compositor | Outputs, input and focus, window placement, rendering and frame scheduling | Own the display session. Keep settings clients and model calls off the render/input path. |
| Desktop shell | Panel, launcher, workspaces, notifications and settings | Render from typed desktop state. Restarting the shell must not terminate client applications; verify this in the prototype. |
| Configuration service | Schema, validation, revisions, preview, persistence and rollback | Runs in the user session. Enforce access and confirmation here, not in a model prompt or renderer. |
| Agent adapters | Translate an explicit user request into a bounded configuration proposal | Use the same typed interface as Settings. Do not grant shell, root or window/input access via this interface. |

```text
               Settings UI                 Optional agent adapter
                    |                    (local or remote model)
                    |                             |
                    +------ typed proposal -------+
                                  |
                         Configuration service
                  validate · preview · apply · rollback
                        |         revision store
                        |
                  Wayland compositor + shell
                        |
        Linux kernel, base distribution and application stack
```

## Wayland and application compatibility

Start with one output and nested development sessions. Validate the compositor with ordinary Wayland apps before desktop integration. Test input, focus, output hotplug, display scaling, clipboard and keyboard layouts as separate capabilities, not a single “Wayland works” checkbox. Accessibility tooling, screen capture and application permissions should follow established desktop protocols where possible. Evaluate XWayland for legacy clients; it is not a substitute for native Wayland support. Do not announce compatibility until a test matrix identifies exactly what works.

Prototype a maintained compositor framework rather than writing rendering and device handling from scratch; choose based on supported protocols, hardware coverage, reviewable security boundaries, licensing and maintenance burden. Shell interaction must continue to work with no AI adapter installed, poor connectivity, or a failed model call.

## Declarative configuration

Use a versioned schema for supported desktop settings, starting with color, typography, spacing and panel layout. A settings file is data, never executable code. The service exposes an authenticated user-session interface that grants narrowly scoped permissions, for example reading available theme tokens or proposing a change to the panel layout. Unknown keys and out-of-range values are rejected; a proposal cannot query private data or extend its own permissions.

1. **Propose:** submit a schema version, base revision and a typed patch with only declared operations.
2. **Validate:** check scope, syntax, ranges and cross-field constraints. Reject stale revisions and unsafe values.
3. **Preview:** show a readable diff and, where possible, an isolated rendering. A preview does not rewrite the active profile.
4. **Apply:** require the user’s approval for agent-originated changes and enforce it in the service. Persist the revision atomically, activate only after the shell acknowledges the change, and keep the previous known-good revision.
5. **Roll back:** recover the previous revision from a keyboard-accessible control or recovery path even if a new configuration prevents the shell from starting.

Permission identifiers, proposal format and revision semantics are independent of any AI vendor. The desktop does not bundle a mandatory model, account or API key. Settings and scripted workflows must retain equivalent non-AI paths. An adapter should receive only the minimum settings needed for the user’s request, never unrelated files, application contents, credentials or screen contents by default.

## Accessibility and performance

Keyboard-only navigation, visible focus, accessible names, reduced motion, contrast and readable scaling are release criteria, not extra themes. Exercise input-to-frame latency, frame-time distributions, CPU/RAM use, startup and recovery on documented hardware and VM profiles. Record measurements against a repeatable baseline rather than inventing targets before the prototype. Test at ordinary and fractional scales, with and without animations and AI.

## Dependency and license boundaries

Keep upstream base, third-party compositor dependencies, project code and design assets clearly attributable. Before adopting a dependency, record its license, linkage and redistribution obligations, update path and security ownership. Maintain license notices and an inventory for distributed builds. Keep optional AI providers behind adapters and do not include weights, SDKs or assets without redistribution rights. Upstream licenses stay intact; this document does not designate the project’s own license.

## Candidate module development

Beyond ordinary layout settings, agents may generate or rewrite replaceable modules in an isolated project workspace. Candidate builds require validation, tests, a restricted preview, owner approval, and versioned deployment with a known-good recovery path. See [Agent-driven desktop engineering](AGENT-EXTENSIBILITY.md).
