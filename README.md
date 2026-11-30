# nrp-repo-hydrate

Executable run plan hydrating a portfolio app from the start-app / hologram-start-app scaffolds — token substitution with a tokens-gone gate, DB/Valkey provisioning (user-gated), .infra-config.yaml registration, a committed .base-hydration.yaml provenance manifest, the known-defect drift audit, backend tests + frontend build proof, and an optional Authentik OIDC lane gated on the live SSO killer tests.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-repo-hydrate ~/.claude/skills/nrp-repo-hydrate
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-repo-hydrate/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
