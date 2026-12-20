---
name: file-upload-safety
description: "Accept user files without accepting attacks."
---

# File Upload Safety

Accept user files without accepting attacks.

## Workflow

1. Validate type by content sniffing and an allowlist, never by extension alone.
2. Store uploads outside the web root or in object storage, served with safe content types.
3. Rename files to random ids; keep the original name only as display metadata.
4. Cap size and count, scan where feasible, and strip metadata like EXIF location.
5. Serve downloads with Content-Disposition attachment for anything user-supplied.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.
- Document what was actually done, with dates and versions, so results stay reproducible.
