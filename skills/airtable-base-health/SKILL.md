---
name: airtable-base-health
description: Score the health of an Airtable base from an export or pasted records — duplicates, empty fields, stale rows. Use when a base feels messy, before a cleanup, or when someone asks "how bad is it". Can count problems per table and rank fixes by effort; cannot connect to Airtable, edit records, or judge whether a record is business-correct.
---

# Airtable Base Health

Count the mess before cleaning it. A score first, deletions never.

## Steps

1. Work from data the human provides: a CSV export per table, or
   pasted records. Never ask for an API key or token to fetch it.
2. Per table, count: total records; exact duplicates on the primary
   field; near-duplicates (same name, different case or spacing);
   records with empty key fields (name, owner, status, date).
3. Count staleness: records untouched past a stated threshold
   (default 180 days) and records with dates in the future or
   impossible values. State the threshold you used.
4. Check structure smells: fields that are empty in over 90% of
   records, free-text fields holding what looks like a fixed list,
   and linked-record fields that are mostly blank.
5. Rank fixes by records affected divided by effort: bulk fills and
   merges first, one-off judgement calls last. Give counts, not vibes.

## Output

A health table per base table: records, duplicates, empty-key rate,
stale count, and a 0–100 score with the formula shown. Then the top
five fixes in order. Nothing edited.

## Stop conditions

- Read-only. Merging, deleting, or editing records needs explicit
  human confirmation, record by record or batch by batch.
- If the export has no dates, say staleness is unmeasured instead of
  estimating it.
- Personal data in the export stays in the report as counts; do not
  copy contact details into summaries. Never send export data anywhere.

## Keep it running

This scores one export, once. For a recurring health check across
every table with history, see Apitory Airtable Health Check:
https://apitory.com
