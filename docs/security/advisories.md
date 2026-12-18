# Published advisories

These are the security advisories the maintainers have published for OpenLearnX. Each links to the
full GitHub Security Advisory, which is the source of truth. Only fixed, public issues are listed here.

Data below was read from the GitHub advisory database on 2026-12-19.

| Advisory | CVE | Severity | Published | Affected | Fixed in | Weakness | Summary |
|---|---|---|---|---|---|---|---|
| [GHSA-hhqx-vwf3-c8f5](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-hhqx-vwf3-c8f5) | none | High | 2026-12-13 | <= 3.0.1 | 3.0.2 | CWE-78, CWE-184 | Non-Python sandbox validator bypass through string concatenation and reflection reaches command execution inside the sandbox. Residual of GHSA-rw3v-xxwg-3p4g |
| [GHSA-p7p9-jc8p-p38m](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-p7p9-jc8p-p38m) | none | High | 2026-11-22 | <= 2.0.4 | 3.0.1 | CWE-287 | Authentication bypass through client-controlled identity headers (`X-Wallet-Address`, `X-User-ID`) |
| [GHSA-6jh7-q9mf-9p28](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-6jh7-q9mf-9p28) | none | Critical | 2026-11-22 | <= 2.0.4 | 3.0.1 | CWE-287 | Wallet login signature verification bypass leading to full account takeover |
| [GHSA-fhwv-x9rc-w3qw](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-fhwv-x9rc-w3qw) | none | High | 2026-11-22 | <= 2.0.4 | 3.0.1 | CWE-287, CWE-290 | `verify_wallet_authentication()` accepts an unauthenticated identity header after the JWT check fails |
| [GHSA-rw3v-xxwg-3p4g](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-rw3v-xxwg-3p4g) | none | High | 2026-11-22 | <= 2.0.4 | 3.0.1 | CWE-78 | Python sandbox validator bypass through `__builtins__.__dict__['__import__']` reaches subprocess execution. Residual of CVE-2026-41900 |
| [GHSA-223g-f5mq-gw33](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-223g-f5mq-gw33) | CVE-2026-44720 | Medium | 2026-05-08 | < 2.0.3 | 2.0.4 | CWE-287, CWE-347 | JWT signature verification disabled, leading to account takeover |
| [GHSA-8h25-q488-4hxw](https://github.com/th30d4y/OpenLearnX/security/advisories/GHSA-8h25-q488-4hxw) | CVE-2026-41900 | High | 2026-04-19 | 2.0.1 | 2.0.3 | CWE-78, CWE-94, CWE-250, CWE-284, CWE-693 | Remote code execution through a Python sandbox escape in the code execution environment |

!!! note
    Severity labels are the ones recorded on each advisory. The advisory titles for GHSA-223g-f5mq-gw33
    and GHSA-8h25-q488-4hxw describe the impact as critical, while the recorded severity differs.
    Treat all authentication and execution advisories as urgent.

## Patterns worth knowing

- **Sandbox validators were bypassed three times** (GHSA-8h25, GHSA-rw3v, GHSA-hhqx). Each fix closed
  one bypass and a variant followed. Do not rely on filtering source code for safety.
- **Identity was trusted from the client twice** (GHSA-p7p9, GHSA-fhwv). Identity must come only
  from a verified token or signature.
- **Signature checks must fail closed.** GHSA-223g and GHSA-6jh7 were both cases where a failed or
  skipped verification still produced a session.

## Which version should I run?

Run the newest release. The latest advisory (GHSA-hhqx-vwf3-c8f5) is fixed in **3.0.2**, so anything
older than that has at least one published issue. Check the
[releases page](https://github.com/th30d4y/OpenLearnX/releases) for the current version.

## Keeping this page current

Advisories are listed after they are published on GitHub. To list them yourself:

```bash
gh api repos/th30d4y/OpenLearnX/security-advisories --jq '.[] | select(.state=="published") | .ghsa_id + " " + .summary'
```
