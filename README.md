# backend-development-skills

Practical backend development skills: safe migrations, idempotent jobs, caching, logging, and session design. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [api-versioning](skills/api-versioning/SKILL.md) | Evolve an API without breaking existing clients. |
| [database-migrations-safe](skills/database-migrations-safe/SKILL.md) | Ship schema changes that can roll forward and back. |
| [background-jobs-idempotent](skills/background-jobs-idempotent/SKILL.md) | Design jobs that are safe to retry after any failure. |
| [caching-strategy](skills/caching-strategy/SKILL.md) | Cache what helps, invalidate what matters. |
| [logging-structured](skills/logging-structured/SKILL.md) | Log events you can search during an incident. |
| [rate-limit-design](skills/rate-limit-design/SKILL.md) | Limit abuse without punishing normal users. |
| [auth-session-design](skills/auth-session-design/SKILL.md) | Design sessions that are convenient and revocable. |
| [file-upload-safety](skills/file-upload-safety/SKILL.md) | Accept user files without accepting attacks. |
| [backend-health-checks](skills/backend-health-checks/SKILL.md) | Health endpoints that tell the truth to load balancers. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Treat every input as untrusted, keep secrets in a secret manager, and never log credentials or personal data.

## License

MIT. See [LICENSE](LICENSE).
