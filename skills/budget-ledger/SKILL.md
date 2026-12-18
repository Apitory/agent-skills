---
name: budget-ledger
description: Turn monthly income and spending into a simple household budget ledger that shows where the money went. Use when the month ends and you cannot tell what ate the money, or before setting a savings goal. Can total each kind and name the biggest leaks; cannot move money, pay bills, or give financial advice.
---

# Budget Ledger

Money leaves in small pieces. By month end the balance
is lower than expected and nobody can say which piece
did it. A plain ledger by kind makes the pieces visible.

## Steps

1. Start from what you have. A list of income and spending,
   or copies of statements. Leave out account numbers,
   card numbers, and personal details.
2. Write four facts per line. The date, what it was for,
   the amount, and whether it repeats every month.
   Unknown facts stay unknown instead of guessed.
3. Group by kind, such as housing, food, transport, fun,
   and subscriptions. Total each group and the month.
4. Flag subscriptions nobody remembers signing up for, and
   kinds that grew compared with last month, if known.
5. End with the largest group and one leak worth fixing
   first. One fix at a time beats a grand overhaul.

## Output

A ledger grouped by kind with monthly totals, repeating
charges flagged, and the largest group named. Income and
spending totals sit side by side so the gap is plain.

## Stop conditions

- Never move money, pay a bill, cancel a subscription, or
  change any account. Those need explicit human
  confirmation, every time, outside this skill.
- Never copy account numbers, card numbers, or personal
  details into the ledger. Amounts and kinds are enough.
- Never read, request, store, or type credentials. If the
  records sit behind a login wall, stop and report it.
- Never promise savings or give financial advice. This
  shows where money went; what to do next is your call.

## Examples

- Pain: The month ends and the balance is lower than expected, again.
  Ask: "Here is my spending this month with dates and amounts, no account numbers. Group it by kind and show the biggest leaks."
  Flow: Totals by kind -> repeating charges and growth flagged -> fix one leak first -> compare next month the same way.
- Pain: Subscriptions quietly pile up and you lost track of them.
  Ask: "Ledger my repeating charges with amounts and renewal dates. Which ones did I forget about?"
  Flow: Repeating charges listed with yearly cost -> forgotten ones named -> you decide what to cancel -> re-check next quarter.

## Keep it running

This ledgers one pile, once. For a weekly ledger of the
work nobody tracks, see Apitory: https://apitory.com
