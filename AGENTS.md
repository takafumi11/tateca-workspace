# Agent Instructions

This file is the source of truth for agent behavior in this repository. `README.md` is the human-facing overview.

`tateca-workspace` holds Tateca's product-level sources of truth: requirements with acceptance criteria (AC), temporary plans, and agent skills. Implementation lives in the sibling repositories.

Read `product/overview.md` at the start of a session before doing Tateca work.

## Repositories

All Tateca repositories sit side by side in one parent directory. Reach them from here as `../<name>`. If a repository you need is missing, stop and ask the developer to clone it there; do not guess another path.

| Repository | Role |
|---|---|
| `tateca-workspace` | This repository |
| `tateca-backend` | REST API. Go, MySQL, and Firebase Auth on Railway |
| `tateca-web` | Next.js. LP and read-only web view on tateca.net |
| `tateca-ios` | SwiftUI iOS app, the main client |
| `tateca-infrastructure` | AWS CDK. Lambda for the daily exchange-rate update |
| `tateca-config` | Public app config for iOS (`config.tateca.net` on Cloudflare; legacy config on Firebase Hosting) |

System facts that cross repositories:

- API: production `https://api.tateca.net`. There is no staging: each `tateca-backend` PR that changes Go code gets its own Railway environment `pr-<number>`, whose URL the PR comment gives. An iOS Debug build can point at it by setting `API_BASE_URL` in its scheme.
- Authentication: `/internal/**` uses the `X-API-Key` header (called by Lambda). Every other path uses a Firebase ID token.
- Maintenance mode: set `is_maintenance` in `tateca-config`'s `firebase-public/maintenance_mode.json`. Every iOS version reads that file; no app reads `maintenance` in `cloudflare-public/ios/v1/app-config.json` yet. Write `expected_fin_time` in UTC: the app reads it as UTC and shows it in the device's time zone.

## Where Things Live

| Path | Owns |
|---|---|
| `product/overview.md` | What Tateca is, the domain model, cross-domain terms |
| `product/requirements/{domain}.md` | Requirements and ACs for one domain. The agreed source of truth for behavior |
| `plans/` | Plans for work in progress. Delete a plan when its work lands |
| `.claude/skills/` | Agent skills for this project |

## Sources of Truth

- `product/requirements/` is what was agreed. When requirements, tests, and code disagree, align them to the requirements. Changing the requirements needs PdM approval.
- Tests prove each AC by carrying its ID (`{domain} R{n}-AC{m}`, for example `group R2-AC9`). An AC check compares the IDs tests verified with the IDs in `product/requirements/`, in both directions (in `tateca-backend`, `acceptance/run`, which `scripts/check` runs).
- Code is the source of truth for details no AC decides.
- The API shape and the errors each endpoint can return are defined in backend code: handler types and per-endpoint error declarations, compared both ways with what tests observe. Generate OpenAPI from them only when an external party needs it. Do not hand-write API contracts.
- Reasons for technical choices go in the PR description and commits. Record a hard-to-reverse decision as an ADR in `decisions/`, creating the directory when the first one is needed.
- Do not write design docs, task lists, or review-record files.

## How to Work

- Requirements: use the `sdd-requirements` skill to create, update, review, or draft requirements from current behavior.
- Implementation, investigation, bug fixes, and refactoring: use `/tateca-mode` (pstack's poteto-mode plus the Tateca rules in `.claude/skills/tateca-mode/SKILL.md`) in the implementation repository. It is linked from `~/.claude/skills/`, so it works in every Tateca repository.
- For a new feature or a behavior change: requirements first (PdM approval), then black-box tests that carry the AC IDs and fail first, then the implementation, then verification on the running app, then the PR.
- Automate first. Before asking the developer to click through a console or send screenshots (App Store Connect and Xcode Cloud, Railway, Cloudflare, Better Stack, GitHub), check whether an API or CLI can read or do it, and use that. When a credential is missing, ask for a key with the narrowest role that works, stored outside every repository and never pasted into chat. Fall back to manual steps only when no API or CLI exists, and say which step is manual and why. Human gates still apply to what an API call changes.
- Human gates: requirements changes (PdM), API changes clients can see (response shapes and per-endpoint errors; old iOS app versions keep calling the API, so such a change is effectively irreversible), and merges that deploy (the API server, cloud resources, or app config). Agents merge other PRs after an independent verification and passing checks (for `tateca-backend`, the verifier's `scripts/check` run, since its CI no longer runs them; elsewhere, green CI); see `/tateca-mode`.

The move from the old SDD process to this flow is in progress; see `plans/dev-flow.md`.
