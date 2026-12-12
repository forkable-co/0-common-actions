# 0-common-actions

Shared CI for the forkable-co **0 suite** — reusable workflows every app calls, so a CI rule is fixed once
and inherited everywhere. The app-side counterpart of [`0-contrib`](https://github.com/forkable-co/0-contrib)
(standards) and [`0-libs`](https://github.com/forkable-co/0-libs) (shared crates).

## Workflows

### `rust-ci.yml` — backend clippy + tests + RLS integration

Clippy (`-D warnings`), unit tests, and the ignored integration tier against a Postgres service. Apps wire
it up and override only what differs (example defaults shown):

```yaml
# .github/workflows/ci.yml
jobs:
  backend:
    uses: forkable-co/0-common-actions/.github/workflows/rust-ci.yml@main
    # with:
    #   database_url: postgres://myapp_app:myapp_app@localhost:5432/myapp
    #   role_setup_sql: db/init/01-app-role.sql   # '' to skip
    #   integration: true
```

### `web-ci.yml` — frontend pnpm build

```yaml
  web:
    uses: forkable-co/0-common-actions/.github/workflows/web-ci.yml@main
    # with: { working_directory: web, build_script: build }
```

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
the rules under a contributor; `bump-agents.yml` advances the pin in its own PR.

### `bump-agents.yml` — scheduled standards bump

When `0-contrib`'s `main` advances past the app's pinned `.0-contrib-ref`, re-renders `AGENTS.md`, bumps the
pin, and opens a PR. Call it on a schedule:

```yaml
# .github/workflows/bump-agents.yml
name: bump-agents
on:
  schedule: [{ cron: '0 6 * * 1' }]   # Mondays 06:00 UTC
  workflow_dispatch:
jobs:
  bump:
    uses: forkable-co/0-common-actions/.github/workflows/bump-agents.yml@main
```

No token needed — `0-contrib` is public and the PR is opened with the app's `GITHUB_TOKEN`.

## Setup

`0-contrib` and this repo are **public** (standards + CI YAML, no secrets), so the gate needs **no token
and no secret** — a public reusable workflow is callable by a private app, and it checks out the public
`0-contrib` anonymously. The app repos stay private.

The one remaining admin step, per app: add **branch protection** on `main` requiring the `check-agents`
status check.

MPL-2.0.
