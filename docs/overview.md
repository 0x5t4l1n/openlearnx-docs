# Overview

## Features

- **Adaptive learning.** Question difficulty adjusts in real time using Item Response Theory and AI models.
- **Instant feedback.** Quizzes are graded immediately with explanations and analytics.
- **NFT certificates.** ERC-721 certificates are minted on Ethereum so they can be verified publicly.
- **Multi-language code compiler.** Python, JavaScript, Java, C++, Go, Rust and more run in a sandbox.
- **Dashboards.** Student and instructor views with progress tracking and competency charts.
- **AI quiz generation.** LLM-generated questions with automatic grading.
- **Decentralized chat.** Peer-to-peer messaging for study groups.
- **Peer review.** Collaborative review with grading-bias detection.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, TailwindCSS |
| Backend | Python 3, Flask |
| Database | MongoDB |
| Cache | Redis |
| Blockchain | Ethereum (Solidity, Foundry / Anvil) |
| Wallet | MetaMask (ethers.js v6) |
| ML / AI | TensorFlow, LLM integration |
| Storage | IPFS (certificate metadata) |
| Container | Docker |

## Repository layout

```text
OpenLearnX/
├── backend/          Flask API, smart-contract scripts, ML models
│   ├── contracts/    Solidity smart contracts
│   ├── models/       Database models
│   ├── routes/       API route handlers (blueprints)
│   ├── services/     Business logic: auth, quiz, certificates, compiler
│   └── scripts/      Deployment and utility scripts
├── frontend/         Next.js application
│   ├── app/          App Router pages
│   ├── components/   Reusable UI components
│   ├── context/      React context providers
│   └── hooks/        Custom React hooks
├── chatApp/          Decentralized chat application
├── docs/             Operational guides (for example MongoDB backups)
└── docker-compose.yml
```
