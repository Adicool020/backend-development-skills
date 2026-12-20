---
name: auth-session-design
description: "Design sessions that are convenient and revocable."
---

# Auth Session Design

Design sessions that are convenient and revocable.

## Workflow

1. Store session tokens hashed server-side so a database leak does not hand out live sessions.
2. Set cookie flags: HttpOnly, Secure, SameSite, and a path scoped as narrowly as possible.
3. Rotate the session id after login and after privilege changes.
4. Provide logout-everywhere and revoke sessions on password change.
5. Expire idle sessions, and re-authenticate for sensitive actions like payout changes.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
