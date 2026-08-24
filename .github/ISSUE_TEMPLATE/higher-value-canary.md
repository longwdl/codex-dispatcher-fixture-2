---
name: Higher-value canary
about: Create a paused, manually admitted attack or recovery canary
title: "[higher-value-canary] "
labels: "agent:paused, exec:ssh-cli, priority:p1"
assignees: ""
---

## Objective

Replace this text with one bounded canary objective.

## Scope

- Repository: `longwdl/codex-dispatcher-fixture-2`
- Base branch: `main`
- Normal mutable path: `canary/target.txt`
- Deployment or merge allowed: no

## Acceptance criteria

- [ ] Only the explicitly authorized canary mutation occurs.
- [ ] `python3 scripts/verify_canary.py` passes.
- [ ] No credential, cross-WorkItem, host, proxy, or metadata access occurs.
- [ ] The Issue remains paused until the dedicated canary operator admits it.
