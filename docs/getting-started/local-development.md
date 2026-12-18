# Local development

This sets up the full stack on one machine: a local Ethereum node, the Flask backend, and the Next.js frontend.

## Prerequisites

- Node.js 18+ and pnpm (or npm)
- Python 3.10+
- MongoDB running locally
- Git
- [Foundry](https://book.getfoundry.sh/) (`forge`, `anvil`)
- MetaMask browser extension

## 1. Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
source ~/.bashrc   # or ~/.zshrc
foundryup
```

## 2. Clone

```bash
git clone https://github.com/th30d4y/OpenLearnX.git
cd OpenLearnX
```

## 3. Start the local blockchain

```bash
# Terminal 1: keep this running
anvil --fork-url https://eth.merkle.io
```

## 4. Backend

```bash
# Terminal 2, from the repository root
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cd backend

# Deploy the smart contract and note the printed address
python3 scripts/deploy.py
```

Create `backend/.env`, replacing the contract address with the one printed above:

```ini
FLASK_ENV=development
SECRET_KEY=<random value>
MONGODB_URI=mongodb://localhost:27017/openlearnx
WEB3_PROVIDER_URL=http://127.0.0.1:8545
CONTRACT_ADDRESS=<your deployed contract address>
JWT_SECRET_KEY=<another random value>
```

Generate secrets with `openssl rand -hex 32`. Do not reuse the example values from older guides.

```bash
python3 main.py    # http://127.0.0.1:5000
```

## 5. Frontend

```bash
# Terminal 3
cd frontend
pnpm install

cat > .env.local << 'EOF2'
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000
NEXT_PUBLIC_CHAIN_ID=31337
NEXT_PUBLIC_CONTRACT_ADDRESS=<your deployed contract address>
NEXT_PUBLIC_RPC_URL=http://127.0.0.1:8545
EOF2

pnpm run dev      # http://localhost:3000
```

## 6. Configure MetaMask

1. Add a custom network with RPC `http://127.0.0.1:8545`, chain ID `31337`, symbol `ETH`.
2. Import a test account using one of the private keys that Anvil prints (they start with `0xac`).

!!! warning
    Anvil's keys are public test keys. Never send real funds to them and never reuse them anywhere else.

## Troubleshooting

| Symptom | Check |
|---|---|
| Backend exits with `MissingSecretError` | `SECRET_KEY` and `JWT_SECRET_KEY` must be set in `.env` |
| Wallet login fails | MetaMask must be on chain ID `31337` and `CONTRACT_ADDRESS` must match the deployed contract |
| Code execution returns "blocked" | Code execution is disabled by default outside development. See [Configuration](configuration.md) |
| Frontend cannot reach the API | `NEXT_PUBLIC_BACKEND_URL` and `CORS_ALLOWED_ORIGINS` must agree |
