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
    secrets:
      contrib_token: ${{ secrets.CONTRIB_RO_TOKEN }}
```

The app records which `0-contrib` commit it rendered against in a **`.0-contrib-ref`** file (a full sha).
The workflow re-renders against that pin and diffs — so a change to the standards doesn't silently rewrite
the rules under a contributor; a bump bot advances the pin in its own PR.

## One-time org setup (needs an admin — not done by this scaffold)

Because the 0 repos are **private**, Actions in one repo cannot clone another without a token:

1. **`CONTRIB_RO_TOKEN`** — add an **organization secret** (Settings ▸ Secrets ▸ Actions) that is a
   fine-grained PAT or GitHub App token with **`contents: read` on `0-contrib`** only, exposed to the app
   repos. The workflow passes it to `actions/checkout`.
2. **Reusable-workflow access** — in this repo: Settings ▸ Actions ▸ General ▸ *Access* →
   "Accessible from repositories owned by forkable-co", so apps may call these workflows.
3. **Branch protection** — in each app, require the `check-agents` status check on `main`.

MPL-2.0.
