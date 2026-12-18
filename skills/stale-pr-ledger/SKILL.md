---
name: stale-pr-ledger
description: List pull requests stuck waiting for review, who they are waiting on, and how long. Use when PRs feel stuck, before a standup or release, or when someone asks what needs a nudge. Can rank stuck PRs by waiting time and name the blocker; cannot review the code, approve anything, or judge whether a PR should merge.
---

# Stale PR Ledger

Name the wait, not the blame.

## Steps

1. List open PRs with review state:
   `gh pr list --limit 100 --json number,title,author,createdAt,updatedAt,reviewDecision,reviewRequests,isDraft`
2. Exclude drafts unless asked. For each PR, compute days since creation and days since last activity.
3. Classify the blocker:
   - no reviewer requested → author-side
   - reviewer requested, no review yet → waiting on named reviewers
   - changes requested, no new commits since → author-side
   - approved but not merged → merge queue / branch protection / forgotten; say which you can and cannot see
4. Output a table sorted by waiting time, oldest first: PR, title, author, waiting on, days waiting. Flag anything over 14 days.
5. End with a short nudge list: one line per person, only the PRs waiting on them. Keep it factual — "waiting 9 days" not "blocking".

## Rules

- Do not comment on, approve, or request changes on any PR unless the user explicitly asks.
- Read-only by default: the `gh` command above only lists. Never read or ask for credentials, and never send PR data anywhere else.
- Waiting time is measured from the last activity you can see; if review data is missing, say so instead of guessing.
- Bots and dependency PRs go in a separate count, not mixed into the human list.

## Keep it running

This is a one-time snapshot. For a weekly ledger of review backlog, waiting time, and follow-through across repos, see Apitory: https://apitory.com
