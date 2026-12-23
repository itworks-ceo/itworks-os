# Roadmap and release gates

This is a proposed sequence, not a schedule or a statement of completed work. Each stage has concrete evidence required before moving on. Earlier private Linux experiments are described in [development history](DEVELOPMENT-HISTORY.md); the public gates track reproducible evidence rather than implying all exploration starts from zero.

| Stage | Build | Exit gate |
| --- | --- | --- |
| 0. Foundation | Compare a small set of maintained Linux bases and Wayland frameworks. Define module boundaries, dependency and licensing rules, and a reproducible dev environment. | A clean machine can reproduce the reference environment; decision records explain the chosen base and framework. |
| 1. Nested Wayland prototype | Start and stop a nested compositor; launch reference applications; handle focus, common keyboard input, rendering and one output. | Document supported apps and known gaps. Replay a small input/focus suite and capture repeatable frame metrics. |
| 2. Desktop shell | Add panel, launcher, workspace navigation, notifications and settings. Test shell restart and recovery independently of compositor lifetime. | Core workflows pass keyboard-only checks; app windows survive a shell restart; failed shell startup has a usable recovery path. |
| 3. Configuration API | Implement schema, scoped access, validation, diff/preview, atomic activation and rollback. Start with desktop appearance and layout, not privileged system configuration. | Fixtures prove conflicting, invalid and unauthorized patches do not activate. Rollback works after a rejected or interrupted change; manual settings work without an agent. |
| 4. Optional agent adapter | Add one replaceable adapter for bounded human-language proposals. Test a second implementation or a local stub against the same contract. | Agent cannot apply a change without approval or exceed its scope. Unsupported requests fail clearly, and turning the adapter off does not impair the desktop. |
| 5. Experimental image | Package an experimental image for a documented architecture and hardware/VM matrix. Exercise output scaling, accessibility, compatibility, performance and failure recovery. | Publish reproducible build steps, license notices, test results, limitations and a clean rollback path. |
| 6. Developer preview | Publish an expressly experimental release and contributor guidance. Triage compatibility issues from documented environments. | Versioned artifacts, installation/recovery instructions and known limitations are available. No unsupported stability or hardware claims. |

## Cross-cutting checks

- Track a small, reproducible client matrix: native Wayland first; XWayland only when tested.
- Preserve screen reader and keyboard workflows, contrast, reduced motion, and scaling while changing visuals.
- Measure startup time, input/frame latency under load, idle CPU and memory on the same configurations each run.
- Document privacy and security separately from usability. An offline or missing model must never block desktop use.
- Before shipping dependencies or assets, include attribution and verify redistribution rights. Keep base distro, frameworks and language provisional until the Stage 0 review.
