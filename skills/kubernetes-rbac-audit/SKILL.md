---
name: kubernetes-rbac-audit
description: "Audit who can do what in a cluster, including service accounts."
---

# Kubernetes Rbac Audit

Audit who can do what in a cluster, including service accounts.

## Workflow

1. List bindings that grant cluster-admin or wildcard verbs and justify each.
2. Check service accounts mounted into pods that never call the API.
3. Verify network policies actually segment namespaces, not just exist.
4. Confirm pod security standards block privileged and host-network pods.
5. Test that a compromised pod cannot reach the cloud metadata endpoint.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
