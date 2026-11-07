---
title: 'Refactor sweep'
type: chore
ticket: '11'
created: '2026-11-07'
status: blocked
baseline_revision: '0cb49286c3076642c2df01e185d942cfcb5c9aec'
route: oneshot
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
followup_review_recommended: false
context: []
warnings: []
operator_actions:
  - "Leave Actions > Keep alive alone until its next scheduled run: a manual run reports the test row first, and it emails whoever started it."
  - "In the hosted project's SQL editor (mzbblbgmrvcgvzxwhptm) run: insert into internal.job_failures (job, error_code) values ('dw7-check', 'manual_check');"
  - "Wait for the next scheduled Keep alive run (05:17 or 17:17 UTC). Confirm it is red with an error naming dw7-check, and that GitHub emailed the owner about it."
  - "In the same SQL editor run: delete from internal.job_failures where job = 'dw7-check';"
  - "If the email reached the owner, set DW-7 in _bmad-output/initiative-capacitor-supabase-port/deferred-work.md to status: done 2026-11-<day>, with resolution: verified by the owner's scheduled-run check (story 1.11). If no email came, leave DW-7 open and file the fix as a new story: call the enable endpoint with the owner's token instead of github.token."
closes_deferred: [DW-1, DW-6]
deferred:
  - summary: >-
      Carried from DW-6 to epic-invite-sign-in: a twice-daily keep-alive sees only the last 6 hours of pg_net responses, because pg_net deletes net._http_response rows after pg_net.ttl, so the first pg_net call (sweep-storage, called by pg_cron) needs a way to report older failures.
    evidence: |-
      DW-6 (story 1.7): pg_net.ttl is 6 hours, context sighup; postgres cannot raise it, so no migration can. R8 and AD-21 fix the keep-alive at twice daily. No pg_net call exists in this epic; the spine's AD-21 and Per-environment settings make sweep-storage (epic-invite-sign-in, cron-called through pg_net) the first one, then send-push (epic-notifications). Options for that epic or the architect: a check every 6 hours or less, or a pg_cron job that copies non-2xx net._http_response rows into internal.job_failures before they expire. Choosing one changes AD-21's cadence or adds a job, so it is not refactor-sweep work.
    location: >-
      supabase/migrations/20261106230000_enable_cron_net_and_job_health.sql (http source of public.job_health); owner: epic-invite-sign-in, first pg_net call
    severity: medium
  - summary: >-
      The spine still names scripts/package-live-update.sh, which story 1.14 renamed to scripts/write-latest-json.sh, in AD-24's Rule and the Structural Seed.
    evidence: |-
      architecture-capacitor-supabase-port.md lines 326, 330 and 419 name scripts/package-live-update.sh; the file is gone and scripts/write-latest-json.sh writes updates/latest.json. Stories 1.14 and 1.16 both left this for the architect (epic Decision 2026-11-07, "the spine's AD-24 and Structural Seed name the old path until the architect next amends them"). A build that reads the spine looks for a script that does not exist.
    location: >-
      _bmad-output/initiative-capacitor-supabase-port/architecture-capacitor-supabase-port/architecture-capacitor-supabase-port.md (AD-24 Rule, Structural Seed); owner: the architect, through bmad-architecture
    severity: low
blocked_at: "2026-11-07"
blocked_reason: "awaiting operator: Leave Actions > Keep alive alone until its next scheduled run: a manual run reports the test row first, and it emails whoever started it.; In the hosted project's SQL editor (mzbblbgmrvcgvzxwhptm) run: insert into internal.job_failures (job, error_code) values ('dw7-check', 'manual_check');; Wait for the next scheduled Keep alive run (05:17 or 17:17 UTC). Confirm it is red with an error naming dw7-check, and that GitHub emailed the owner about it.; In the same SQL editor run: delete from internal.job_failures where job = 'dw7-check';; If the email reached the owner, set DW-7 in _bmad-output/initiative-capacitor-supabase-port/deferred-work.md to status: done 2026-11-<day>, with resolution: verified by the owner's scheduled-run check (story 1.11). If no email came, leave DW-7 open and file the fix as a new story: call the enable endpoint with the owner's token instead of github.token."
---

<intent-contract>

## Intent

**Problem:** This epic's plans and reviews left items open: ledger entries DW-1, DW-6 and DW-7 (`deferred-work.md`), and two stale comments that their stories were not allowed to edit, in `scripts/deploy-gate.sh:29` (1.14: "The live update is ...", from the removed iOS zip) and `app/src/api/client.ts:12-13` (1.17: "the shell today never builds it", false since `main.tsx` calls `startAuth()`). One more, the spine naming `scripts/package-live-update.sh`, belongs to the architect.

**Approach:** Fix the two stale texts in place, wording only. Close DW-1: the last Deploy run on main (42420378528, commit 3d20db4) ran `supabase config push`, which reported Remote API and Auth config up to date, so the hosted exposed schemas match `config.toml`'s `["public", "graphql_public"]` and sign-up is pushed; then `scripts/check-hosted-config.sh` asserted `disable_signup = true` and the run passed. Carry DW-6 and the spine leftover forward as new deferred entries, each naming its owner (above). DW-7 needs a failing *scheduled* run and the owner's inbox. Every keep-alive run since story 1.7 that failed or ran the re-enable job was manual (three runs), and both scheduled runs were green. So it is left to the owner as operator actions, and the result decides whether DW-7 closes or a fix is filed.

</intent-contract>

## Implementation Notes

Oneshot: two comment or message lines in two files, plus ledger bookkeeping that this plan's frontmatter declares (bmad-loop applies `closes_deferred` and files `deferred`). No behavior changes. `deploy-gate.sh`'s message goes to stderr. `test-check-site.sh` compares only the `deploy=...` stdout line.

- Files: `scripts/deploy-gate.sh:29` now says "The live latest.json names '<id>'", the file it actually reads. `app/src/api/client.ts:12-13` now says the client is built on first call, which `startAuth()` in `main.tsx` makes at startup.
- DW-1 evidence re-checked in the Deploy log of run 42420378528: config push printed "Remote API config is up to date" and "Remote Auth config is up to date", and the hosted check printed `OK: sign-up (disable_signup = true)`.
- DW-7 is not in `closes_deferred`, because bmad-loop applies that list when the commit is made, before the owner's check. The operator actions say how to settle it.
- Verification: shellcheck clean; `scripts/test-check-site.sh` passed all 15 cases, including the 5 deploy-gate cases; lint 0, typecheck 0; `vitest run src/api` 45/45; the stale-text grep has no match.
- Review patch: the deploy-gate message now reads "The live latest.json version is '<id>'", or 'missing or unreadable' when nothing was read. It replaces the "names '<id>'" wording above.

## Plan Change Log

## Review Triage Log

### 2026-11-07 — Review pass
- verdicts: 4 findings — high 0, medium 0, low 3, false 1, maybe-false 0
- findings:
  - `[low]` `[reject]` DW-7 has no `operator_actions` yet, though the plan says it does. True at review time, but the fix edits this build's plan. The invocation already has finalization write `operator_actions` with status awaiting-operator, and Finalize did. DW-7 closes or becomes a new story only after the owner's check, so it is neither in `closes_deferred` nor re-filed.
  - `[low]` `[reject]` `closes_deferred` marks DW-6 "resolved by story 1.11" although the pg_net gap remains. The new entry's summary opens "Carried from DW-6", so the link survives, and leaving DW-6 open beside the new entry would duplicate one open item. The fix edits this build's plan.
  - `[false]` `[reject]` The sweep left out story 1.17's 500 kB chunk warning and the owner's shell throwing at `npm run dev`. Neither is deferred work. 1.17 recorded both as residual consequences, not work left undone: the warning is advisory, and the throw comes from the owner's shell exporting another project's URL, not from repo code. The `client.ts` comment differs because 1.17 called it stale and was forbidden to edit it.
  - `[low]` `[patch]` `deploy-gate.sh:29` printed "latest.json names 'none'" when no file was read. Patched: it now prints "The live latest.json version is '<id>'", or 'missing or unreadable' when nothing was read. Re-ran all verification: shellcheck clean, 15/15 site and gate cases, lint 0, typecheck 0, vitest 45/45, grep no match.

## Verification

**Commands:**
- `shellcheck scripts/deploy-gate.sh` -- expected: no output
- `scripts/test-check-site.sh` -- expected: every case passes, exit 0 (covers deploy-gate.sh)
- `cd app && npm ci && npm run lint && npm run typecheck && npx vitest run src/api` -- expected: all pass
- `git grep -n -i -E "live update|never builds it" -- app/src scripts` -- expected: no match
- `git diff --stat 0cb49286c3076642c2df01e185d942cfcb5c9aec` -- expected: only `scripts/deploy-gate.sh`, `app/src/api/client.ts` and this plan

## Auto Run Result

**Status: awaiting-operator.** Everything an agent can do is committed. DW-7 needs a failing scheduled run and the owner's inbox (operator_actions).

**Summary:** Sweep of what this epic's plans and reviews deferred. Five items were named at the start:
- **DW-1:** closed (`closes_deferred`). The last Deploy on main, run 42420378528, pushed the hosted config ("Remote API config is up to date", "Remote Auth config is up to date") and asserted `disable_signup = true`. The exposed schemas therefore match `config.toml`'s `public, graphql_public`, and sign-up is off.
- **DW-6:** carried forward as a new deferred entry owned by epic-invite-sign-in, whose `sweep-storage` makes the first pg_net call. Choosing the fix changes AD-21's cadence or adds a job, so it is not cleanup.
- **DW-7:** open until the owner's check (operator_actions).
- **The spine's stale `scripts/package-live-update.sh` name:** new deferred entry for the architect.
- **The stale comments left by 1.14 and 1.17:** fixed.

**Files changed:**
- `scripts/deploy-gate.sh`: its stderr message names latest.json's version, or says 'missing or unreadable', instead of the removed "live update".
- `app/src/api/client.ts`: the comment now says `startAuth()` builds the client at startup.
- This plan.

**Review findings:** quick lens, 4 findings.
- Patched 1 (low): the deploy-gate wording.
- Deferred 0 from review. The two `deferred` entries are planned carry-forwards.
- Rejected 3:
  - DW-7's missing operator actions: fixing it edits this plan, and Finalize wrote them as the invocation directs.
  - DW-6 marked resolved: fixing it edits this plan, and the new entry links it.
  - The chunk warning and dev-shell throw: false, they were not deferred work.

**Follow-up review recommended: false.** Patched: high 0, medium 0, low 1.

**Verification:**
- `shellcheck scripts/deploy-gate.sh` clean.
- `scripts/test-check-site.sh`: all 15 cases as expected, including the 5 deploy-gate cases.
- `npm ci`, lint 0, typecheck 0, `vitest run src/api` 45/45.
- The stale-text grep has no match.
- The diff since baseline holds only the two files and this plan.
- Main's latest Tests and Deploy runs (3d20db4) are green.

**Residual risks:**
- CI on main for this commit runs after the merge (the orchestrator's verification).
- DW-6's gap stays real until epic-invite-sign-in adds its first pg_net call and picks a fix.
- DW-7 stays unverified until the scheduled-run check.

