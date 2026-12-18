---
name: research-brief-ledger
description: Turn research into a claim ledger where every claim carries its source, date, and a verified or unverified flag. Use when researching a topic, comparing options, or before a decision that rests on outside facts. Can separate checked facts from guesses; cannot guarantee a source is right or replace reading it.
---

# Research Brief Ledger

A brief you cannot check is an opinion with headings. Every claim
here carries where it came from, or it is marked unverified.

## Steps

1. Write the question and the decision it feeds in one line each.
   Split it into claims that could each be true or false alone.
2. For each claim, find the primary source first: official docs,
   the paper, the filing, the repo itself. Summaries and roundups
   are pointers, not sources.
3. Ledger each claim: claim, source, date of the source, and what
   you actually read (full text, section, or snippet only).
4. Mark each claim verified, contradicted, or unverified. A claim
   resting on one secondary source stays unverified.
5. Count disagreement instead of averaging it: how many sources
   say each version, and which are primary.
6. Close with what would change the answer, and the cheapest
   check that could settle the biggest unverified claim.

## Output

A claim ledger: claim, source, date, status, and the open items
ranked by how much the decision depends on them.

## Stop conditions

- Never send the brief, the sources, or the ledger anywhere;
  searching sends the query itself to that service, nothing more.
- Never read, request, store, or type credentials. If a source
  sits behind a login wall, stop and report the wall.
- Spending, sending, submitting, or deciding on the brief needs
  explicit human confirmation. This skill only checks and records.
- Never upgrade an unverified claim in the summary. If it was not
  checked, the summary says so.

## Keep it running

This checks one brief, once. For recurring ledger checks on the
work nobody tracks, see Apitory: https://apitory.com

Inspired by mattpocock/skills (MIT); original implementation.
