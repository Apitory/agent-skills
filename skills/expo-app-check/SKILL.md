---
name: expo-app-check
description: Ledger an Expo app's pre-release gaps across config, permissions, and build settings before submission. Use when preparing a store submission, a first production build, or when a build fails review. Can flag missing config and risky permissions from what you show it; cannot build, submit, or guarantee store approval.
---

# Expo App Check

Most store rejections are config, not code. Check the config
while it is still cheap to fix.

## Steps

1. Read what is shown: app.json or app.config, eas.json, the
   permission list, and the target stores. Note what is missing
   from the pile before judging what is in it.
2. Check identity: name, slug, bundle identifier, package name,
   version and build numbers, icon and splash at store sizes.
3. Check permissions one by one: each one named, each with a
   reason a reviewer would accept, none requested "just in case".
4. Check build settings: production profile present, credentials
   managed by the platform or the human, update channel and
   runtime version set so updates cannot break old installs.
5. Check the store surface: privacy policy URL, data collection
   answers matching the permissions, screenshots at required
   sizes, a test account plan if login is required.
6. Rank gaps by rejection risk: submission blockers first, then
   review questions, then polish. Name the owner of each fix.

## Output

A pre-release ledger: gap, where it sits, rejection risk, the
fix, and who owns it. Blockers first.

## Stop conditions

- Never build, submit, or publish anything. Checking the config
  is the whole job.
- Never send the config, the ledger, or store material anywhere.
- Never read, request, store, or type credentials, signing keys,
  or store passwords. If one appears, stop and report it.
- Submitting, paying store fees, or changing signing setup needs
  explicit human confirmation.

## Keep it running

This checks one release, once. For recurring ledger checks on
the work nobody tracks, see Apitory: https://apitory.com

Inspired by expo/skills (MIT); original implementation.
