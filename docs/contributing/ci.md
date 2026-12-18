# CI and checks

Every pull request runs these GitHub Actions workflows. Run the equivalent locally first.

## CI workflow (`ci.yml`)

Runs on pull requests and on pushes to `main`.

| Job | What it does |
|---|---|
| Backend unit tests and pip audit | Runs each `backend/test_*.py`, then checks that code execution is blocked when `ENABLE_CODE_EXECUTION=false`, then runs `pip-audit` |
| Frontend lint, typecheck and build | `pnpm run lint`, `pnpm exec tsc --noEmit`, `pnpm audit --prod`, then builds the Next.js standalone bundle |
| Docker build, Compose E2E and Trivy scan | Builds the image, starts the Compose stack, and scans the image with Trivy |

Lint, typecheck and audit steps currently report without failing the build. Do not add new warnings.
The build, the backend tests, and the sandbox-isolation check must pass.

## Run it locally

```bash
# Backend
for f in backend/test_*.py; do python "$f"; done
PYTHONPATH=backend ENABLE_CODE_EXECUTION=false python -c '
from services.real_compiler_service import RealCompilerService
res = RealCompilerService().execute_code("print(1)", "python")
assert not res.get("success"), res
print("sandbox isolation ok")'

# Frontend
cd frontend && pnpm run lint && pnpm exec tsc --noEmit && pnpm run build
```

## Other automation

| Workflow | Purpose |
|---|---|
| `codeql.yml` | Static analysis for security issues |
| `dependabot-auto-merge.yml` | Merges eligible dependency updates |
| `package.yml` | Builds and publishes the container image to GHCR |
| `publish-npm.yml` | Publishes `@th30d4y/openlearnx` to npm |
| `greetings.yml` | Welcomes first-time issue and PR authors |

Dependabot opens weekly updates for npm, pip, GitHub Actions and Docker.

## If CI fails

1. Open the failing job and read the first error, not the last.
2. Reproduce it with the commands above.
3. Push a fix to the same branch. CI re-runs automatically.
4. If a failure looks unrelated to your change, say so in the pull request and link the log.
