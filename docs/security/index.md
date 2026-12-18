# Security overview

OpenLearnX handles wallet logins, runs user-submitted code, and mints on-chain certificates. Each of
those is a high-value target. This page summarises the attack surface and the project's history.
Reporting steps are in [Reporting a vulnerability](reporting.md).

## Attack surface

| Area | What can go wrong | Where it lives |
|---|---|---|
| Authentication | Forged or unverified identity, token signature checks skipped, replayed nonces | `routes/auth.py`, `services/wallet_service.py` |
| Identity headers | Trusting a client-supplied wallet or user ID | Auth helpers in the backend |
| Code execution | Sandbox escape, validator bypass, resource exhaustion | `routes/compiler.py`, `routes/coding.py`, `services/real_compiler_service.py` |
| Admin API | Raw database read and write, user takeover | `routes/admin.py` |
| Certificates | Unauthorised minting, key exposure, diagnostic endpoints | `routes/certificate.py`, `web3_service.py` |
| AI quiz generation | Prompt injection, provider key leakage, cost abuse | `services/ai_quiz_service.py` |
| Uploads | Unsafe file types, path traversal | `/api/auth/upload-image`, exam question upload |
| Dependencies | Known CVEs in Python and npm packages | `requirements.txt`, `frontend/package.json` |
| Containers | Over-privileged runtime, exposed ports, mounted Docker socket | `Dockerfile`, `docker-compose.yml` |

## What the project already does

- The container runs as the non-root user `appuser` (UID 10001).
- The host Docker socket is not mounted.
- Code execution is off by default in containers (`ENABLE_CODE_EXECUTION=false`).
- Production refuses to start without `SECRET_KEY`, `JWT_SECRET_KEY` and `ADMIN_TOKEN`.
- MongoDB and Redis publish no host ports.
- CI runs CodeQL, `pip-audit`, `pnpm audit` and a Trivy image scan. Dependabot watches npm, pip, GitHub Actions and Docker.

## History in one paragraph

Published advisories fall into two families. **Authentication** bugs: JWT signature verification
disabled, wallet signature verification bypass, and acceptance of client-supplied identity headers.
**Sandbox** bugs: repeated validator bypasses that reached command execution, each fixed and then
found to have a residual variant. The pattern is that denylist-style validation keeps getting
bypassed, so the real boundary has to be the isolation around the process, not the source filter.
Details and fixed versions are on the [advisories page](advisories.md).

!!! tip "What to do if you run an old version"
    Upgrade to the latest release first. Every published advisory lists a fixed version.
    If you cannot upgrade, keep code execution disabled and do not expose the API to the internet.
