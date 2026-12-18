---
name: dependency-supply-chain
description: "Reduce the risk that a dependency update becomes your incident."
---

# Dependency Supply Chain

Reduce the risk that a dependency update becomes your incident.

## Workflow

1. Lock versions and verify checksums or signatures where the ecosystem supports them.
2. Review new transitive dependencies, not only direct ones.
3. Watch for typosquatted names and recently transferred package ownership.
4. Delay adopting brand-new releases for critical paths when practical.
5. Keep an SBOM so a disclosed CVE maps to affected services in minutes.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
