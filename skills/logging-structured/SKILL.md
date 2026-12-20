---
name: logging-structured
description: "Log events you can search during an incident."
---

# Structured Logging

Log events you can search during an incident.

## Workflow

1. Log structured fields (event, user id hash, request id, duration, status), not prose sentences.
2. Propagate one request id across services so a single trace tells the whole story.
3. Never log passwords, tokens, full card numbers, or private message content.
4. Use levels consistently: error means a human may need to act.
5. Sample high-volume debug logs; keep errors and audit events complete.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
