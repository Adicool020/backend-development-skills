---
name: caching-strategy
description: "Cache what helps, invalidate what matters."
---

# Caching Strategy

Cache what helps, invalidate what matters.

## Workflow

1. Name the stale-data tolerance per endpoint before choosing a TTL.
2. Cache at the closest layer that is still correct: CDN, app memory, then shared cache.
3. Use versioned keys or explicit invalidation on writes; TTL alone is not invalidation.
4. Protect against stampedes with request coalescing or stale-while-revalidate.
5. Measure hit rate and origin load; a cache nobody measures may be pure risk.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
