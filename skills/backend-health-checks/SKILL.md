---
name: backend-health-checks
description: "Health endpoints that tell the truth to load balancers."
---

# Backend Health Checks

Health endpoints that tell the truth to load balancers.

## Workflow

1. Separate liveness (process up) from readiness (dependencies reachable).
2. Check the database and critical queues in readiness, with short timeouts.
3. Return a plain status and version; never leak config, hosts, or secrets.
4. Make checks cheap enough to run every few seconds without load.
5. Alert on readiness flapping; it usually precedes a real outage.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
