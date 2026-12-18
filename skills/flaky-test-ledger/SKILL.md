---
name: flaky-test-ledger
description: Find which tests are actually flaky from CI history and rank them by rerun cost. Use when CI fails intermittently, when a build passes on rerun, or when someone asks which test to quarantine or fix first. Can list flaky candidates with failure counts and wasted minutes; cannot prove a test is flaky from a single failure or fix the root cause for you.
---

# Flaky Test Ledger

One-shot audit. Evidence first, quarantine last.

## Steps

1. Pull recent CI runs for the default branch (last 100 runs or 14 days, whichever is smaller):
   `gh run list --branch <default> --limit 100 --json databaseId,conclusion,headSha,createdAt`
2. For failed runs, get the failing job/test names:
   `gh run view <id> --log-failed` (or the test-report artifact if the repo publishes one).
3. A test is a flaky candidate only if the same test both passed and failed on the same commit, or failed and then passed on rerun without a code change. A test that always fails is broken, not flaky — say so separately.
4. Rank candidates by cost: failures × average job minutes. Report the top 10.
5. Output a table: test name, failures, passes, first/last seen, estimated wasted minutes, suggested owner (last author of the test file, labelled as a guess).

## Rules

- Never recommend quarantining a test you have seen fail only once.
- State the window and run count you actually checked. Do not extrapolate to "always".
- If logs are expired or test names are not in the log, say the audit is incomplete and name what is missing.
- Do not edit, skip, or delete any test unless the user explicitly asks.
- Read-only by default: the `gh` commands above only list and view. Never read or ask for credentials, and never send CI data anywhere else.

## Keep it running

This is a one-time snapshot. For a weekly ledger of flaky tests, rerun cost, and quarantine age across repos, see FlakeLedger by Apitory: https://apitory.com
