# Configuration

Configuration is by environment variables. Copy `.env.example` to `.env` and fill it in.

## Required in production

Production deployments refuse to start without the first three.

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session secret |
| `JWT_SECRET_KEY` | Signing key for JWTs |
| `ADMIN_TOKEN` | Authenticates admin API calls |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB root password (Compose) |

## Common settings

| Variable | Purpose |
|---|---|
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB root user (default `openlearnx`) |
| `FLASK_ENV` | `development` or `production` |
| `OPENLEARNX_PORT` | Host port for the Compose stack |
| `CORS_ALLOWED_ORIGINS` | Origins the API will accept. Keep this to your real frontend origin |
| `ENABLE_CODE_EXECUTION` | Turns the code runner on or off. Defaults to `false` in container deployments |

## AI providers (optional)

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | OpenAI-backed quiz generation |
| `GEMINI_API_KEY` | Gemini-backed quiz generation |

## Blockchain

| Variable | Purpose |
|---|---|
| `WEB3_PROVIDER_URL` | JSON-RPC endpoint |
| `CONTRACT_ADDRESS` | Deployed certificate contract |
| `MINTER_PRIVATE_KEY` | Key that mints certificates |
| `DEPLOYER_PRIVATE_KEY` | Key that deploys the contract |

!!! danger "Never commit keys"
    Do not put `MINTER_PRIVATE_KEY` or `DEPLOYER_PRIVATE_KEY` in `.env.example`, in the repository,
    or in an image layer. Use a secrets manager or your orchestrator's secret store, and use a key
    that holds only the gas it needs.

## Code execution

The code runner is the highest-risk feature. It is off by default in containers, and the host Docker
socket is never mounted. Read [Security overview](../security/index.md) before turning it on.
