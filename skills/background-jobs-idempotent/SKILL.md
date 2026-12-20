---
name: background-jobs-idempotent
description: "Design jobs that are safe to retry after any failure."
---

# Idempotent Background Jobs

Design jobs that are safe to retry after any failure.

## Workflow

1. Give each job a unique idempotency key derived from the work itself, not the attempt.
2. Check-and-record completion in the same transaction as the side effect where possible.
3. Assume at-least-once delivery: duplicates will happen, so make the second run a no-op.
4. Use bounded retries with backoff and a dead-letter queue a human actually reads.
5. Log job id, attempt, and outcome so stuck work is visible.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
