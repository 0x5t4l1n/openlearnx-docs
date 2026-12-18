# Docker self-hosting

OpenLearnX publishes a multi-service image to GitHub Container Registry. It runs the Next.js
standalone frontend, Flask under Gunicorn, and Nginx as a non-root user. Nginx forwards `/api/`
to Flask and serves the frontend on the same origin.

## Pull the image

```bash
docker pull ghcr.io/th30d4y/openlearnx:latest
```

| Tag | Meaning |
|---|---|
| `latest` | Latest validated build from `main` |
| `sha-<commit>` | Immutable build for one commit |
| `vX.Y.Z` | Release built from a `v*.*.*` Git tag |

Pin a `vX.Y.Z` or `sha-` tag in production so upgrades are deliberate.

## Run with Docker Compose

```bash
git clone https://github.com/th30d4y/OpenLearnX.git
cd OpenLearnX
cp .env.example .env
# Fill every secret with: openssl rand -hex 32
docker compose up -d
```

Open <http://127.0.0.1:8080>. The port is bound to localhost by default.

To build from your working tree instead of pulling the image:

```bash
docker compose up -d --build
```

The stack starts MongoDB (`mongo:7`) and Redis (`redis:7-alpine`) on an internal
`openlearnx-network` bridge. Neither publishes a host port.

## Volumes

| Volume | Mount |
|---|---|
| `mongodb_data` | `/data/db` |
| `redis_data` | `/data` |
| `app_uploads` | `/app/uploads` |
| `app_logs` | `/app/logs` |

For scheduled MongoDB backups, see the
[backup guide](https://github.com/th30d4y/OpenLearnX/blob/main/docs/mongodb-backups.md) in the main repository.

## Optional local blockchain

```bash
docker compose --profile blockchain up -d
```

This starts Foundry Anvil on `http://127.0.0.1:8545` with chain ID `31337`.

## Troubleshooting

- **`MissingSecretError` on startup.** `.env` must define `SECRET_KEY`, `JWT_SECRET_KEY`,
  `ADMIN_TOKEN` and `MONGO_INITDB_ROOT_PASSWORD`.
- **`/api/health` returns 503.** Run `docker compose logs mongodb openlearnx` and confirm
  MongoDB is healthy and the credentials match.
- **GHCR pull denied.** The `ghcr.io/th30d4y/openlearnx` package must be set to public.
