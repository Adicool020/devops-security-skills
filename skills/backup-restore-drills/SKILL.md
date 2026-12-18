---
name: backup-restore-drills
description: "Prove backups work by restoring them, not by trusting green checkmarks."
---

# Backup Restore Drills

Prove backups work by restoring them, not by trusting green checkmarks.

## Workflow

1. Restore into an isolated environment on a fixed schedule.
2. Time the restore; an untested backup has unknown recovery time.
3. Check backups are encrypted and stored under separate credentials.
4. Verify point-in-time recovery covers the window your incidents need.
5. Write down who can authorize a restore and how they authenticate.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
