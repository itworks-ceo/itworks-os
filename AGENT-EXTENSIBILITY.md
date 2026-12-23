# Agent-driven Desktop Engineering

**Status:** design proposal. A capability to rewrite modular desktop code is the central goal; no such runtime is shipped yet.

## The problem

Today an assistant can edit a Linux desktop configuration or even rewrite shell components, but direct changes to a running system can leave users without a working session. It Works OS aims to provide a deliberate development and deployment boundary, so an AI coding agent can generate substantial desktop changes rather than merely toggle predefined preferences.

## Two levels of personalization

1. **Configuration:** validated declarative changes such as dock placement, launcher style, panel layout, workspaces and appearance. Fast preview and reversible transactions through a documented API.
2. **Extensibility:** an agent may propose new or rewritten modules using a documented desktop module contract. Source edits and builds occur in a restricted development workspace, not in the active system image. Modules remain replaceable and versioned.

Both paths share the same permission model and recovery principles. The user may choose any compatible agent, or work manually. The OS does not require a cloud AI account.

## Proposed lifecycle

- **Describe:** the user describes a workflow or desired visual change.
- **Plan:** an agent identifies the affected desktop modules and proposes changes.
- **Edit and build:** it writes source files in a dedicated project workspace, uses approved dependencies, and produces a candidate module artifact. It cannot write to the protected core through the personalization API.
- **Validate and test:** enforce interface contracts, dependency policy, sandbox boundaries, accessibility and performance checks, and representative input/window-management tests.
- **Preview:** launch the candidate in a restricted preview session with synthetic test data. Show the affected layout and capabilities to the owner.
- **Approve and activate:** after user approval, atomically select the staged module version. Retain a known-good version and independent recovery controls.
- **Observe and recover:** health checks, crash monitoring and user-triggered rollback restore the previous working desktop if necessary. Errors must not silently grant greater access.

The architecture should tolerate failure. No promise is made that every generated modification is safe or correct; untested changes cannot be represented as production-ready.

## Module contract requirements

Proposed requirements include versioned component schemas, explicit capabilities, narrowly scoped IPC, a staging versus active registry, reproducible build metadata, compatibility checks, and a fail-safe basic shell that is independent of generated modules.

Security-critical functions (boot integrity, kernel, session authentication, credentials, permission policy and system updates) are outside this desktop extension API. Modifications there require a separate, deliberate development and release process.
