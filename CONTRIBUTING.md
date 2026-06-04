# Contributing to Hermes Memory

## Branch Model

```
main          ← production releases, tagged
develop       ← default, all PRs target here
release/*     ← milestone cuts from develop
hotfix/*      ← emergency fixes → main + develop
feature/*     ← card-level work from develop
```

## Standards

- Commits: [Conventional Commits](https://www.conventionalcommits.org/)
- Docs: YAML frontmatter required (`type`, `version`, `status`, `owner`, `date`)
- SOUL files: all agents in `souls/` directory
- Tests: `audit/` directory with phase-gate validation scripts

## Before Opening a PR

1. Update `CHANGELOG.md` under `[Unreleased]`
2. Run auditor phase-gate checks: `python scripts/audit.py`
3. Ensure all SOUL agents are valid YAML