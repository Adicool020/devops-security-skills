---
name: ci-pipeline-injection
description: "Find untrusted input reaching shell steps in CI workflows."
---

# Ci Pipeline Injection

Find untrusted input reaching shell steps in CI workflows.

## Workflow

1. List every trigger and who can fire it, especially pull requests from forks.
2. Trace event fields (titles, branch names, commit messages) into run: commands.
3. Check whether secrets are exposed to jobs that execute untrusted code.
4. Verify pinned action versions use full commit SHAs, not mutable tags.
5. Confirm workflow permissions default to read-only and widen per job only.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
