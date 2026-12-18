# How to contribute

Contributions are welcome: bug fixes, features, tests, translations and documentation.
Start with an issue or a small pull request. First-time contributors get a greeting from the repository bot.

## The short version

1. Fork <https://github.com/th30d4y/OpenLearnX> and clone your fork.
2. Get the app running with [Local development](../getting-started/local-development.md).
3. Create a branch from `main`.
4. Make a focused change and add or update tests.
5. Run the [checks](ci.md) locally.
6. Push and open a pull request against `main`.

## Ways to help

| Area | Good first work |
|---|---|
| Backend (`backend/`) | Route validation, tests next to `backend/test_*.py`, service bugs |
| Frontend (`frontend/`) | Accessibility, UI states, TypeScript errors, lint warnings |
| Smart contracts (`backend/contracts/`) | Tests and gas review. Do not change deployed behaviour without discussion |
| Docs | Corrections to this site. Source: [openlearnx-docs](https://github.com/0x5t4l1n/openlearnx-docs) |
| Security | Hardening and tests. Report real vulnerabilities privately, see [Reporting](../security/reporting.md) |

## Before you open a pull request

- Search existing issues and pull requests so you do not duplicate work.
- Keep the change small and on one topic. Large changes are easier to review when split.
- Do not commit secrets, `.env` files or private keys.
- Do not include a vulnerability proof of concept in a public pull request. Send it privately.

## Writing a good pull request

- A title that says what changes, for example `fix(coding): reject empty submissions`.
- A description of what and why, and how you tested it.
- A link to the issue it closes, such as `Closes #123`.
- Screenshots for UI changes.

## Code of conduct

Be respectful and constructive. Assume good intent, review the code and not the person, and keep
discussion on the technical merits.

## Getting help

Ask in the `#openlearnx` channel on <https://chat.w4nn4d13.tech> or open a GitHub issue.
