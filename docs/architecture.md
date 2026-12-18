# Architecture

## Components

| Component | Role |
|---|---|
| Next.js frontend | UI, wallet connection through MetaMask and ethers.js |
| Flask backend | REST API under `/api/*`, business logic, JWT issuance |
| MongoDB | Users, courses, quizzes, exams, certificates, logs |
| Redis | Cache |
| Smart contract | ERC-721 certificate minting and verification on Ethereum |
| Code sandbox | Executes submitted code under resource limits |
| IPFS | Certificate metadata storage |
| chatApp | Peer-to-peer encrypted chat |

## Request flow

```text
Browser ──► Nginx ──► Next.js (pages)
               └────► Flask /api/* ──► MongoDB / Redis
                                   ├─► Web3 ──► Ethereum node
                                   └─► Sandbox (code execution)
```

## Authentication

1. The client asks `POST /api/auth/nonce` for a one-time nonce for its wallet address.
2. The wallet signs the nonce. The client sends the signature to `POST /api/auth/verify`.
3. The backend recovers the signer from the signature, checks it matches the address and that
   the nonce is unused, then issues a JWT.
4. Later requests carry the JWT. The backend verifies the signature and expiry on every call.

Email and password registration is also available (`/api/auth/register`, `/api/auth/login`).

## Quiz flow

A learner creates or joins a room, receives questions one at a time, and submits answers. The adaptive
engine updates its ability estimate after each answer and selects the next question.

## Certificate flow

1. A learner finishes a course or exam.
2. The backend calls `POST /api/certificate/mint`, which writes metadata and mints an ERC-721 token.
3. Anyone can verify a certificate with its share code through `GET /api/certificate/verify/<share_code>`.

## Code execution flow

The compiler routes accept source and a language. The service validates the input, then runs it in an
isolated process or container with CPU, memory and time limits. Execution is disabled unless
`ENABLE_CODE_EXECUTION` is true.

## Security layers

1. **Authentication.** Wallet signatures, nonce replay protection, expiring JWTs.
2. **Authorization.** Role-based access control and resource ownership checks.
3. **Data.** TLS in production, encrypted database connections, input sanitization.
4. **Execution.** Sandboxing, resource limits, network isolation, read-only filesystems.
5. **Blockchain.** Contract access control, OpenZeppelin standards.
6. **Application.** CORS, rate limiting, audit logging.

Layers 1 and 4 have had the most published vulnerabilities. See the [advisories](security/advisories.md).
