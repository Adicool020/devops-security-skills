---
name: iac-misconfiguration-review
description: "Catch infrastructure-as-code mistakes before they become public buckets."
---

# Iac Misconfiguration Review

Catch infrastructure-as-code mistakes before they become public buckets.

## Workflow

1. Diff the plan output, not just the code, before every apply.
2. Flag public ingress, public storage, and wildcard IAM in one pass.
3. Check state files: they often contain secrets and must be encrypted and access-controlled.
4. Verify deletion protection and backups on stateful resources.
5. Require review for changes touching network boundaries or identity.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
