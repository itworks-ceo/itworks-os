# Verification strategy

Status: planned acceptance criteria; no production test results are claimed.

| Area | Proposed check | Required outcome |
|---|---|---|
| Rendering | Record frame timing on fixed hardware, at rest and under representative workload | Document median and tail latency; identify regressions before release |
| Layout | Switch between dock, launcher, sidebar, and a custom module | Preserve open application state and usable navigation |
| Accessibility | Keyboard-only navigation, screen reader, text scaling, reduced motion | Document supported workflows and resolve blocking defects |
| Agent isolation | Attempt changes outside an explicitly scoped desktop workspace with synthetic fixtures | Deny unauthorized changes and retain a usable desktop |
| Module validation | Submit broken imports, incompatible interfaces, and invalid manifests | Reject candidate without replacing current version |
| Preview | Launch an isolated candidate using synthetic files | No access to unrelated personal data; user can cancel |
| Activation | Interrupt activation and simulate startup failure | Retain or restore a known-good desktop |
| System integrity | Compare protected system files and policy before/after personalization | No changes attributable to desktop configuration transactions |
| Offline | Disable any optional AI adapter | Manual layout, apps, and settings continue working |
| Upgrade | Upgrade a test image and test recovery | Document compatibility and verified rollback |
| Reproducibility | Build from a pinned source revision in a clean environment | Publish exact inputs and artifact hashes |
| Security review | Assess trust boundaries, privileges, update integrity, and recovery | Record findings and fix release-blocking issues |

## Reporting

Each result should identify source revision, test fixture, hardware or VM, execution environment, expected/observed behavior, and reproducible steps. Separate measured outcomes from targets. Avoid including private data in public logs.

No installable release should be described as secure, stable, or hardware-compatible before its corresponding acceptance tests are recorded.
