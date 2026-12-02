# CI runner (added 2026-12-02)

This repository additionally hosts the **public CI runner workflow** for the
private `garyagentsg/opencode-config` monorepo — canonical: **ADR-016** in that
repo.

- **Workflow YAML only** — no product code, no fixtures, no secrets in git.
- The workflow fetches the private monorepo **at run time** (never published)
  and posts commit statuses back to the private SHA so required checks stay
  green at **$0** (standard runners are free on public repos).
- Inert until the owner adds the two Actions secrets:
  `CI_CHECKOUT_TOKEN` (contents:read, single repo) and `CI_STATUS_TOKEN`
  (statuses:write, single repo). Triggers: `workflow_dispatch` only until then.
- Rollout/rollback and the full workflow-migration tracker live in the private
  repo: `docs/ci-public-runner-recommendation.md`,
  `docs/github-workflow-migration-tracker.md`.
