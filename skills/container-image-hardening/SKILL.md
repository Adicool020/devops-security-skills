---
name: container-image-hardening
description: "Review container images for attack surface you can actually remove."
---

# Container Image Hardening

Review container images for attack surface you can actually remove.

## Workflow

1. Start from the smallest base that runs the app; justify every extra package.
2. Run as a non-root user and drop capabilities the process never uses.
3. Scan for known CVEs and fix by rebuilding, not by suppressing findings.
4. Check no secrets are baked into layers, build args, or image history.
5. Pin base images by digest and rebuild on a schedule.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.
- Document what was actually done, with dates and versions, so results stay reproducible.
