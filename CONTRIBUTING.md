# Contributing to It Works OS

It Works OS is at the requirements and architecture stage. Useful contributions right now include focused design proposals, accessibility reviews, dependency evaluations, and small reproducible prototypes. Do not assume there is an installed system, a stable API, or a prescribed toolchain yet.

## Start here

Read the [product vision](PRODUCT-VISION.md), [architecture direction](ARCHITECTURE.md), and [roadmap](ROADMAP.md). Use English for public issues, design proposals, pull requests, and documentation so collaborators can review the same material.

- **Small fixes:** open a focused pull request for factual corrections, wording, or broken links.
- **Bugs and gaps:** search existing issues first. Report what you expected, what you observed, and how to reproduce it. For a prototype, include its revision, relevant hardware or VM setup, and log excerpts with personal data removed.
- **Design and architecture changes:** open an issue before implementing significant changes. For a substantial proposal, attach a short design RFC with the problem, users affected, alternatives, proposed design, trade-offs, compatibility and accessibility impact, privacy implications where relevant, and a practical test plan. Record the outcome in the issue or design document.
- **Security concerns:** do not post credentials, sensitive logs, or working exploit details in public issues. Use the repository's private vulnerability reporting channel if enabled.

## Preparing a change

1. Work on one issue or proposal at a time. Keep unrelated refactors separate.
2. Explain why the change is useful and what it does not cover. Link the issue or RFC when available.
3. For a prototype or code change, give exact reproduction or test steps and the outcome. If a check cannot run yet, say why. Use synthetic data rather than real user information.
4. For UI changes, show relevant before/after states and document keyboard navigation, focus, text scaling, and any reduced-motion changes that affect the feature.
5. If you add a dependency or upstream code, document its upstream source, precise revision, license, and why the dependency is needed. Keep required notices and attributions intact.

Review prioritizes correctness, maintenance cost, accessibility, reproducibility, compatibility, and whether the change fits the agreed product goals. An idea can be welcome even if it is not ready to merge.

## Licensing

Original project code is intended to be distributed under **GNU General Public License version 3 (GPL‑3.0)**. Upstream components, dependencies, and third-party assets retain their own applicable license terms. Verify compatibility before importing material, include its notices, and identify the source clearly. Do not submit code or assets that you do not have the right to contribute. Repository license files and per-component notices govern the corresponding material.
