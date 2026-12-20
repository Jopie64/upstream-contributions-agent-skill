---
name: upstream-contributions
description: Workflow rules for contributing to upstream repositories and fork PRs — branch checks, guideline docs, fork-first review, close-out, and testing. Load when opening, rebasing, reviewing or closing an upstream or fork PR, or when checking whether upstream's default branch or release is actually current.
---

# Upstream Contributions

- **Check all upstream branches before opening or rebasing**, not only the default branch and PRs: fetch with prune and list recent branches (including automation/run branches such as `auto/*`). A maintainer's refactors and ports can live on an unmerged branch while the default branch stays frozen.
- **Read the repo's contribution, AI-agent and other guideline docs before working on a PR**; they define the required checks, conventions and forbidden patterns.
- **Fork workflow**: develop on a fork branch and open an internal review PR on the fork first for CI and review; open the upstream PR from the same branch only after the local one is approved. Fork PRs get the same care (English PR text).
- **Close-out**: when an upstream PR is merged, closed as superseded, or ported by the maintainer, close the matching internal fork PR with a comment linking the upstream PR and the porting/merge commit. Keep the branch as history and leave no parallel review PRs open.
- **Test against real shapes**: for a fix that probes or identifies live system state, verify it against every real entry/launch form, not only a synthetic fixture. When uncertainty would violate the invariant being protected, choose the conservative outcome.
