---
name: tateca-mode
description: Tateca's working mode, layered on pstack's poteto-mode. Use when the user types /tateca-mode or asks to work on Tateca (tateca-backend, tateca-web, tateca-ios, tateca-workspace) the Tateca way.
disable-model-invocation: true
---

# Tateca mode

Work as poteto-mode does, plus the rules below. Where they conflict, these rules win.

## Start

1. Read pstack's poteto-mode in full and follow it: the newest `~/.claude/plugins/cache/cursor-plugins/pstack/*/skills/poteto-mode/SKILL.md`, and the Claude Code adapter it names. Pick the playbook it would pick.
2. Read `tateca-workspace/AGENTS.md` and `tateca-workspace/product/overview.md`. Reach the other repositories as siblings (`../tateca-backend`, `../tateca-web`, `../tateca-ios`, `../tateca-infrastructure`, `../tateca-config`). If one is missing, stop and ask.
3. Write everything the user reads in Japanese: replies, messages to agents and sessions, and tool descriptions. This holds right after reading English skills or writing English commits and PRs. Code, commits, and PRs follow each repository's convention.

## Sources of truth

- `tateca-workspace/product/requirements/{domain}.md` is what was agreed. Align tests and code to it. Change it only with the `sdd-requirements` skill and PdM approval.
- Tests prove an AC by carrying its ID (`{domain} R{n}-AC{m}`). Code decides only what no AC decides.
- The API shape and each endpoint's errors live in backend code: handler types and the error declaration next to each handler. Do not hand-write OpenAPI.
- Put reasons in the PR and commits. Do not write design docs, task lists, or review files. Work that spans PRs gets a plan in `tateca-workspace/plans/`; delete it when the work lands.

## Changes to poteto-mode's playbooks

- **Feature or behavior change.** Before implementing: the requirements are updated and the PdM approved them (if not, stop and ask). Write black-box tests for each new or changed AC, carrying its ID, and watch them fail for the right reason. Then implement until they pass. poteto-mode's "test only when cheap" does not apply to AC tests. Finish by verifying on the running app with the repository's verify skill.
- **Existing behavior with no AC.** Pin the current behavior with characterization tests first. Then ask the human to sort each observed behavior: intended (becomes an AC through `sdd-requirements`), incidental (stays pinned, no AC), or bug (an issue).
- **Bug fix.** As poteto-mode. If the bug shows a missing AC, ask the PdM whether to add one.
- **Black-box tests** assert only what clients observe through the API. Never read the database in an assertion; seeding reference data in setup is fine. Before recording a golden, run each new test twice against one server and once on a fresh stack. Treat any difference as behavior to model (compare as a set, avoid ties, run in sequence), never as a flake to retry.
- **Errors.** An endpoint returns only the error codes declared next to its handler. Keep the declared codes and the codes tests observe equal, in both directions.
- **Coverage.** Where the repository measures black-box coverage, give every uncovered branch a test or a written reason. When a written reason says no client can reach a line, send the request that would reach it, and keep that request as a test case the reason cites.

## Human gates

Stop and ask before:

- changing requirements or ACs;
- changing a response shape or the errors an endpoint returns (old iOS app versions keep calling the API, so treat such a change as irreversible);
- merging a PR whose merge deploys: its CD changes the API server, cloud resources, or app config. Today that is every PR in `tateca-infrastructure` and `tateca-config`, and a `tateca-backend` PR that changes any file in the `paths` of `.github/workflows/cd-go.yml`, which deploys Go to production. A Go PR's own Railway environment (`pr-<number>`) does not count: it holds only test data and is deleted when the PR closes.

## Waiting on delegated work

When you hand work to an agent, a CI run, or a build, know how long it should take: `tateca-backend` `scripts/check` about 3 minutes, an Xcode Cloud build 15 to 25 minutes, an agent's implementation 30 to 60 minutes. When you hand it off, set something that wakes you at twice that time (a `Monitor`, a background watch, or `/loop`), because a notification may never come. If the work has not reported by then, do not keep waiting. Check its state yourself (`gh pr checks`, `gh run view`, the App Store Connect API). If an agent stopped while it waits on something that already finished, tell it the current state and have it continue. When an agent reports that it is waiting on CI, check that CI yourself right away.

## Merging

Merge every other PR yourself through poteto-mode's Shipping playbook. A PR merges when an agent that did not write its code verified its current head and posted `PASS` or `PASS+NOTES` on it, the checks passed at that head (for `tateca-backend`, the verifier's `scripts/check` summary on the PR, since CI no longer runs them; elsewhere, green CI), and its human gates are cleared (a requirements PR needs the PdM's approval). Keep cross-repository order: merge a requirements PR before the backend PR whose AC check reads it, then rerun `scripts/check` at that backend PR's head, because `acceptance/run` reads the workspace's `main` when it starts. Use the merge method the repository already uses, and read the PR back to confirm it merged.

Keep verification short. Before handing a `tateca-backend` PR over, run only the tests the change touches; the verifier runs `scripts/check`, once per head, with nothing else heavy running beside it. Ask the verifier to break the code and watch a test fail only when a mistake would be costly, such as in how amounts are computed or who may read them, and then in one place. When a new head changes only tests or text, ask for that diff and one `scripts/check`, not the whole review again.

For a `tateca-ios` change, push the branch and tell the PdM its name: the PdM builds it from Xcode onto the test device, and that needs no verification. Verify only before a change goes to TestFlight, which happens when it merges into `main`. Never hold a branch back from device testing to wait for a verifier.

Do not build a stack in which a human merges any PR. A stacked PR merges into its parent's branch, not `main`. Open the next PR against `main` after the first one lands.

## Git and GitHub

- Branch from `origin/main` and unset the new branch's upstream, so a bare `git push` cannot reach `main`.
- Push your own branches without asking. Never push to `main`. Follow any local push rules in `~/.claude/rules/`.
- Push with `git push origin <branch>`, since a branch without an upstream rejects a bare `git push`. Then compare `git ls-remote origin <branch>` with the local head.
- When another session works in parallel, list the files it owns as off-limits in every agent brief.
- In PR and commit text, never put `fix`, `close`, or `resolve` (in any form) right before an issue number, even in a negative sentence. GitHub reads it as closing the issue.
- When splitting work into several commits, check `git diff --cached --stat` before each one; stage deletions with the commit that owns them.
