---
name: issue-triage-ledger
description: Turn a pile of open GitHub issues into a ledger of who each one waits on, for how long, and the next single action. Use when issues feel stuck, before a release or triage meeting, or when nobody knows which issues are actually blocked. Can classify and rank open issues by waiting time; cannot fix, close, label, or comment on any issue.
---

# Issue Triage Ledger

Name the wait and the next move. An old issue is not always a stuck one.

## Steps

1. List open issues with the data you can see:
   `gh issue list --limit 100 --json number,title,author,createdAt,updatedAt,labels,assignees,comments`
2. For each issue, compute days since creation and since last activity.
3. Classify who it waits on:
   - no labels and no assignee → untriaged, waits on maintainers
   - question asked, no reply from reporter → waits on reporter
   - reproduced or accepted, no assignee → waits on an owner
   - assignee set, no activity in 30+ days → waits on assignee; say so
     factually, without guessing why
4. Give each issue exactly one next action in plain words: "label it",
   "ask reporter for version", "assign an owner", "decide: fix or close".
   If you cannot tell from the data, the action is "read the thread".
5. Sort by waiting time, oldest first. Flag anything untouched over
   30 days, and count how many wait on each side.

## Output

A table: issue, title, waiting on, days waiting, next action.
Then three counts: untriaged, waiting on reporter, waiting on maintainers.

## Stop conditions

- Commenting, labeling, assigning, or closing needs explicit human
  confirmation. This skill only reads and ranks.
- Bots and automated reports go in a separate count, not the human list.
- Missing data is reported as missing, never filled in by guessing.
- Never read or ask for credentials, and never send issue data anywhere else.

## Keep it running

This is a one-time snapshot of one repo. For a weekly ledger of issue
and review backlog across repos, with history, see Apitory:
https://apitory.com

Inspired by the github-ops skill in ECC (affaan-m/ECC, MIT), split to this one pain: https://github.com/affaan-m/ECC
