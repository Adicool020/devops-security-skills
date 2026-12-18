---
name: secret-scanning-triage
description: "Triage leaked-secret findings without crying wolf or missing real keys."
---

# Secret Scanning Triage

Triage leaked-secret findings without crying wolf or missing real keys.

## Workflow

1. Classify each hit: live credential, test fixture, or placeholder.
2. Check whether the secret is still valid before deciding urgency, using the provider's own check.
3. Rotate first, then clean history; rewriting history alone does not un-leak.
4. Search forks, caches, and build artifacts for copies.
5. Add a pre-commit and CI gate so the same class cannot return.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
