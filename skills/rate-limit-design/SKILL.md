---
name: rate-limit-design
description: "Limit abuse without punishing normal users."
---

# Rate Limit Design

Limit abuse without punishing normal users.

## Workflow

1. Limit by the right key: account for authenticated abuse, IP plus account for login attempts.
2. Return 429 with Retry-After and a clear message; silent drops look like outages.
3. Use stricter limits on expensive or sensitive endpoints (login, password reset, export).
4. Allow bursts with a token bucket instead of a hard per-minute wall.
5. Monitor limit hits; a spike is either an attack or a bug in your own client.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
