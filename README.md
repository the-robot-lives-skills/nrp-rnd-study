# nrp-refactor

Executable run plan (noizu.run-plan/v1) that refactors an existing module, class, or concern without changing behavior: characterization baseline green BEFORE any change (halting intake gate), a frozen target-interface contract with explicit user approval, a shim layer with old and new paths both live, piecewise migration in commits that each pass a changed-line budget check, a full-suite + typecheck + lint integration gate with the shim removed or documented as a permanent seam, and a cutover record plus feature PR toward the base branch.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-refactor ~/.claude/skills/nrp-refactor
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-refactor/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
