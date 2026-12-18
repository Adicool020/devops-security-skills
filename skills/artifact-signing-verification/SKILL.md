---
name: artifact-signing-verification
description: "Make sure what you deploy is what you built."
---

# Artifact Signing Verification

Make sure what you deploy is what you built.

## Workflow

1. Sign artifacts at build time with a key the build job cannot export.
2. Verify signatures at deploy time and fail closed on mismatch.
3. Record provenance: source commit, builder, and materials for each artifact.
4. Protect the signing identity like a production credential.
5. Practice revoking a compromised key before you need to.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
