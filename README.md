# 0-common-actions

Shared CI for the forkable-co **0 suite** — reusable workflows every app calls, so a CI rule is fixed once
and inherited everywhere. The app-side counterpart of [`0-contrib`](https://github.com/forkable-co/0-contrib)
(standards) and [`0-libs`](https://github.com/forkable-co/0-libs) (shared crates).

## Workflows

### `check-agents.yml` — standards drift gate

Fails a PR whose committed `AGENTS.md` is **missing, hand-edited, or out of date** with the pinned
`0-contrib` standards. This is what *ensures* every repo carries the current rules — enforcement lives in
CI, not in anyone's memory.

**Use it** from an app repo:

```yaml
# .github/workflows/agents.yml
name: agents
on: [pull_request]
jobs:
  check-agents:
    uses: forkable-co/0-common-actions/.github/workflows/check-agents.yml@main
```

The app records which `0-contrib` commit it rendered against in a **`.0-contrib-ref`** file (a full sha).
The workflow re-renders against that pin and diffs — so a change to the standards doesn't silently rewrite
the rules under a contributor; a bump bot advances the pin in its own PR.

## Setup

`0-contrib` and this repo are **public** (standards + CI YAML, no secrets), so the gate needs **no token
and no secret** — a public reusable workflow is callable by a private app, and it checks out the public
`0-contrib` anonymously. The app repos stay private.

The one remaining admin step, per app: add **branch protection** on `main` requiring the `check-agents`
status check.

MPL-2.0.
