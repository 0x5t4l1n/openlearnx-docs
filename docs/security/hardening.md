# Hardening checklist

Use this before exposing an instance to other people.

## Secrets and keys

- [ ] `SECRET_KEY`, `JWT_SECRET_KEY` and `ADMIN_TOKEN` are unique random values (`openssl rand -hex 32`).
- [ ] `MONGO_INITDB_ROOT_PASSWORD` is strong and not reused.
- [ ] `MINTER_PRIVATE_KEY` and `DEPLOYER_PRIVATE_KEY` come from a secrets store, never from git or an image layer.
- [ ] The minter key holds only the gas it needs.
- [ ] No Anvil test key is used outside local development.

## Network

- [ ] The app is behind TLS (a reverse proxy or load balancer).
- [ ] `CORS_ALLOWED_ORIGINS` lists only your real frontend origin.
- [ ] MongoDB and Redis are not reachable from the internet. The default Compose file already keeps them internal.
- [ ] The Compose port stays bound to `127.0.0.1` unless a reverse proxy fronts it.
- [ ] Admin routes (`/api/admin/*`) are not reachable from the public internet, or sit behind an IP allowlist or VPN.

## Authentication

- [ ] You run a release that includes the fixes in the [advisories](advisories.md) (3.0.2 or newer).
- [ ] No proxy or client sets `X-Wallet-Address` or `X-User-ID` on requests you trust. Strip them at the edge.
- [ ] Tokens have a short lifetime.

## Code execution

- [ ] `ENABLE_CODE_EXECUTION=false` unless you need it.
- [ ] If it is on, the runner has no network access, no host mounts, and CPU, memory, process and time limits.
- [ ] The Docker socket is never mounted into the application container.
- [ ] You treat the sandbox as the boundary. Source-code validation is only a first filter.

## Endpoints to disable or restrict

These are diagnostics or debug helpers that should not be public:

- `/api/quizzes/debug/questions`
- `/api/exam/debug-join-data` and `/api/exam/test`
- `/api/certificate/test-db`, `/api/certificate/test-generation`, `/api/certificate/list-all`
- `/api/compiler/test`

## Operations

- [ ] MongoDB backups are scheduled and a restore has been tested.
- [ ] Image tags are pinned (`vX.Y.Z` or `sha-<commit>`), not `latest`.
- [ ] You watch the repository's Dependabot and CodeQL alerts, and subscribe to its security advisories.
- [ ] Logs do not contain tokens, signatures or private keys.
