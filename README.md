# Soroban Token Factory

Deploy SEP-41 compliant tokens on Stellar in seconds. A Soroban factory contract and no-code UI for launching custom tokens without writing a single line of Rust.

## Features

- Deploy new SEP-41 tokens from a single factory contract
- Configurable name, symbol, decimals, admin address, and max supply
- No-code launcher UI — fill a form, click deploy
- TypeScript SDK for programmatic token launches
- Deployed token registry queryable by deployer address

## Technical Architecture

- **Smart Contracts:** Rust + Soroban SDK. The `Factory` contract uses `env.deployer()` to instantiate `TokenTemplate` WASM bytecode with constructor parameters. Each deployed token is stored in a `Map<Address, Vec<ContractId>>` registry keyed by deployer. Tokens comply with SEP-41 (Stellar's fungible token standard).
- **TypeScript SDK:** `deployToken({ name, symbol, decimals, admin, maxSupply })` returns the new contract ID. `listDeployedTokens(deployer)` fetches the deployer's token registry. Built on `stellar-sdk` simulation and submission flow.
- **Frontend:** Next.js 14 + Tailwind CSS. A multi-step form for token configuration. Post-deploy summary showing contract ID, Stellar Explorer link, and a shareable token page URL.

## Project Structure
soroban-token-factory/
├── contracts/
│   ├── factory/
│   │   ├── src/lib.rs
│   │   └── Cargo.toml
│   └── token_template/
│       ├── src/lib.rs
│       └── Cargo.toml
├── frontend/
│   └── src/
│       ├── components/
│       ├── hooks/
│       └── lib/
├── sdk/
│   └── src/index.ts
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/deploy.sh
└── docs/sep41-compliance.md
## Getting Started

### Prerequisites
- Rust + `soroban-cli` installed
- Node.js >= 18
- Freighter browser wallet

### Install & Run

bash
cd contracts/factory && soroban contract build
cd contracts/token_template && soroban contract build
bash scripts/deploy.sh

cd frontend && npm install && npm run dev
Drips Wave Program
This repository participates in the Drips Wave Program — an on-chain funding mechanism that routes rewards directly to contributors who solve scoped GitHub issues.
How to Earn Rewards as a Contributor
Create a Drips account — Go to drips.network, connect your wallet (MetaMask or WalletConnect), and complete account setup.
Browse open issues — Check the Issues tab of this repo. Each issue is tagged with a complexity label:
complexity: trivial — Small fixes, docs, test cases for token params (~low reward)
complexity: medium — Token registry UI, CSV batch deploy, SDK improvements (~mid reward)
complexity: high — Pausable/mintable extensions, access control roles, upgrade pattern (~high reward)
Claim your issue — Comment on the issue you want to work on. The maintainer will assign it to you via Drips.
Submit a PR — Fork the repo, create a branch git checkout -b feat/your-feature, and open a PR referencing the issue number.
Get paid — Once the PR is merged and verified, rewards are streamed directly to your wallet via Drips.
Contribution Guide
Fork the repo and create a branch: git checkout -b feat/your-feature
Write tests for any contract changes
Open a PR with a clear description and link to the claimed issue
License
MIT