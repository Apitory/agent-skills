---
name: safe-browser-check
description: Check the live state of a web page read-only and leave evidence of what was seen. Use when someone asks "is it up", "did the page change", or "confirm what the site shows" before acting. Can open, read, screenshot, and compare against a stated expectation; cannot log in, submit forms, buy, or change anything on the site.
---

# Safe Browser Check

Look, record, report. Checking a page is not permission to act on it.

## Steps

1. State the expectation first, in one line: which URL, what should be
   visible, and what would count as wrong. No expectation, no verdict —
   only a description.
2. Open the page read-only. Do not click through dialogs that commit
   anything (accept, confirm, pay, delete). Dismissing a cookie banner
   to see the page is fine; agreeing to terms is not.
3. Record evidence as you go: final URL after redirects, page title,
   the exact visible text that matches or breaks the expectation, and
   a screenshot when the layout itself is the claim.
4. Note what the page did not show: missing sections, error banners,
   login walls. Absence is a finding, not a blank to fill with a guess.
5. Compare and report in three parts: expected, observed, difference.
   If the page could not be reached, say so with the error shown —
   never report a cached or remembered version as current.

## Output

A short check note: URL, time, expected vs observed, evidence
(screenshot or quoted text), and one verdict line: matches, differs,
or could not check.

## Stop conditions

- Login, form submission, purchase, posting, or any state change needs
  explicit human confirmation. Stop at the wall and report the wall.
- If the page asks for credentials, a one-time code, or payment,
  stop. Never type secrets into a page to finish a check.
- Two failed loads of the same URL: stop and report the failure
  instead of retrying with variations.
- Never send page contents or user data anywhere else; the report stays
  with the user. Opening the URL sends that request to the site itself.

## Keep it running

This checks one page at a time, when asked. For scheduled checks with
a history of what changed and when, see Apitory: https://apitory.com

Inspired by agent-browser (vercel-labs/agent-browser, Apache-2.0): https://github.com/vercel-labs/agent-browser
