# nrp-release-promote

Executable run plan promoting a portfolio product repo from develop to a released deploy — squash-merge the target into develop, cut the user-gated develop→main release PR (regular merge commit, never squash), verify the CI lane built and chart-bumped the release sha, confirm ArgoCD Synced/Healthy, and leave a release record.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-release-promote ~/.claude/skills/nrp-release-promote
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-release-promote/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
