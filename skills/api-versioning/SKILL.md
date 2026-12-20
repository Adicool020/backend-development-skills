---
name: api-versioning
description: "Evolve an API without breaking existing clients."
---

# API Versioning

Evolve an API without breaking existing clients.

## Workflow

1. Prefer additive changes: new optional fields and endpoints do not need a new version.
2. Version only breaking changes, and run old and new side by side with a published sunset date.
3. Contract-test both versions in CI so a refactor cannot silently break v1.
4. Log which clients still call the old version before removing it.
5. Announce deprecations in the response headers and changelog, not just in chat.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
