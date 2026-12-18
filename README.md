# Apitory Agent Skills

[![skills.sh](https://skills.sh/b/Apitory/agent-skills)](https://skills.sh/Apitory/agent-skills)

Small, audited skills for AI coding agents. One pain per skill, plain Markdown, no scripts.

[日本語版 README](README.ja.md)

## Skills

| Skill | What it does |
|---|---|
| [no-failure-loop](skills/no-failure-loop/SKILL.md) | Stops an agent from retrying the same failing method. Two attempts, then search official docs and GitHub, explain, try once, record what worked. Includes a delegation clause and a "before saying done" check. |
| [flaky-test-ledger](skills/flaky-test-ledger/SKILL.md) | Finds which tests are actually flaky from CI history and ranks them by rerun cost, with failure counts and wasted minutes. Evidence first, quarantine last. |
| [dependabot-triage](skills/dependabot-triage/SKILL.md) | Triages a pile of open Dependabot or Renovate PRs into a safe merge order, grouped by risk and effort. Sorts the pile; merges nothing without your say-so. |
| [stale-pr-ledger](skills/stale-pr-ledger/SKILL.md) | Lists pull requests stuck waiting for review, who they are waiting on, and how long — ranked by waiting time. Names the wait, not the blame. |
| [find-agent-skills](skills/find-agent-skills/SKILL.md) | Finds an existing agent skill for a task and checks its license, length, and safety before installing. Popular is not the same as checked. |
| [duty-roster-ledger](skills/duty-roster-ledger/SKILL.md) | Builds a duty roster from members, period, and constraints, then counts each person's load and flags gaps and imbalance. |
| [issue-triage-ledger](skills/issue-triage-ledger/SKILL.md) | Turns open issues into a ledger of who each waits on, for how long, and the one next action. Reads and ranks; closes nothing. |
| [safe-browser-check](skills/safe-browser-check/SKILL.md) | Checks a web page read-only against a stated expectation and leaves evidence. Looks and reports; logs in, submits, and buys nothing. |
| [airtable-base-health](skills/airtable-base-health/SKILL.md) | Scores an Airtable base from an export: duplicates, empty key fields, stale records, ranked fixes. Counts the mess; edits nothing. |
| [hubspot-portal-cleanup](skills/hubspot-portal-cleanup/SKILL.md) | Ledgers HubSpot cleanup candidates from exports: duplicates, stale records, unused properties. Candidates only; deletes and merges nothing. |

## Install

With the skills CLI:

```bash
npx skills add Apitory/agent-skills
```

Or copy the skill folder into your agent's skills directory:

```bash
# Claude Code
cp -r skills/no-failure-loop ~/.claude/skills/

# Codex
cp -r skills/no-failure-loop ~/.codex/skills/
```

For any other agent that reads `SKILL.md` files, copy
[`skills/no-failure-loop/SKILL.md`](skills/no-failure-loop/SKILL.md) into its skills directory.

## Why this exists

We built this after our own agent repeated the same failing method and once
reported a "match" it had not actually verified. It is the opposite of an
everything-pack: one small skill for one recurring pain, used daily in production work.

## Audit notes

Every skill in this repo is checked before release:

- Content: Markdown only. No executable code.
- Network: no external sends, no telemetry.
- Credentials: never read, requested, or stored.
- Files: nothing is deleted or modified by the skill itself; it only instructs the agent.

## License

[MIT](LICENSE)

---

Built by [Apitory](https://apitory.com) — ledger-style GitHub apps that watch your
repositories so nothing stalls silently.
