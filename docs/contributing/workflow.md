# Development workflow

## Fork and branch

```bash
git clone https://github.com/<you>/OpenLearnX.git
cd OpenLearnX
git remote add upstream https://github.com/th30d4y/OpenLearnX.git
git fetch upstream
git switch -c fix/short-description upstream/main
```

Keep your branch current:

```bash
git fetch upstream
git rebase upstream/main
```

## Commit messages

The project history uses conventional-style prefixes such as `feat(coding): ...` and `fix: ...`.

```text
fix(auth): reject tokens with an invalid signature

Explain why, not just what. Reference the issue with "Closes #123".
```

Sign your commits if you can. Use your real name and an email you control.

## Backend changes

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cd backend
python test_validator.py            # run an individual test file
```

CI runs every `backend/test_*.py` file with `python <file>`. Add new tests as `backend/test_<topic>.py`
so CI picks them up.

Adding an API route:

1. Add a handler to the right file in `backend/routes/`, on that file's blueprint (`bp`).
2. Blueprints are registered in `backend/main.py` with a URL prefix, for example `/api/auth`.
3. Validate input, check authorisation from the verified token only, and return JSON errors.
4. Add a test, and add the route to the [API reference](../api-reference.md).

## Frontend changes

```bash
cd frontend
pnpm install
pnpm run dev
pnpm run lint
pnpm exec tsc --noEmit
pnpm run build
```

## Docs changes

```bash
git clone https://github.com/0x5t4l1n/openlearnx-docs.git
cd openlearnx-docs
pip install -r requirements.txt
mkdocs serve
```

Run `mkdocs build --strict` before opening a pull request. It fails on broken links.

## Security-sensitive changes

Changes to authentication, the admin API, the code runner or certificates get extra scrutiny.

- Take identity only from a verified JWT or signature. Never from a header the client controls.
- Make verification fail closed: any error means no session.
- Do not widen what the sandbox can reach. Add a test that shows a blocked case stays blocked.
- Do not log tokens, signatures or private keys.
