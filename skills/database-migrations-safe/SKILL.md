---
name: database-migrations-safe
description: "Ship schema changes that can roll forward and back."
---

# Safe Database Migrations

Ship schema changes that can roll forward and back.

## Workflow

1. Split expand and contract: add new columns first, backfill, switch reads, then drop old columns later.
2. Make every migration idempotent or guard it so a rerun after failure is safe.
3. Backfill in small batches with pauses; one giant update locks the table.
4. Test the migration on a production-sized copy and time it before release.
5. Write the rollback step before deploying, even if rollback means a forward fix.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
