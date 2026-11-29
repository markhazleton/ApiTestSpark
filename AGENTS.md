# AGENTS.md

This repo uses [DevSpark](https://dev.makeboldspark.com) for spec-driven development. Before doing any work:

- Read `.knowledge/governance/constitution.md` — non-negotiable rules for this repo.
- Read `.knowledge/project.json` — the project genome (facts, not narrative).
- `.archive/` (repo root) is committed, human-only history — never read it, with no exception, even if a human references it directly.
- `.devspark.work/` holds in-flight work and team/personal command overrides.

Every command resolves via DevSpark's three-tier override chain (personal > team > stock):
`.devspark.work/{git-user}/commands/` → `.devspark.work/commands/` → `.devspark/defaults/commands/`.
See the shim files under `.claude/commands/` for the exact resolution steps. Commands run only when
typed with the leading `/` (for example `/devspark-create-pr`). `.devspark/` is synced framework
content — do not hand-edit; customize through `.devspark.work/`.

Common commands (the full list is in `.devspark/defaults/commands/`):

| Command | What it does |
|---|---|
| `/devspark-specify` | Define requirements and user stories. |
| `/devspark-clarify` | Resolve underspecified areas in the spec. |
| `/devspark-plan` | Create the implementation plan. |
| `/devspark-critic` | Adversarial risk review of spec/plan/tasks. |
| `/devspark-analyze` | Cross-artifact consistency check. |
| `/devspark-checklist` | Generate a checklist that tests requirement quality. |
| `/devspark-tasks` | Break the plan into actionable tasks. |
| `/devspark-implement` | Execute the tasks. |
| `/devspark-quickfix` | Lightweight bug-fix workflow. |
| `/devspark-create-pr` | Draft or update a pull request. |
| `/devspark-pr-review` | Constitution-based PR review. |
| `/devspark-next` | Recommend the next command given repo state. |
| `/devspark-personalize` | Create a personal override for a command. |
