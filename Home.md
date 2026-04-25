# PotBot v2 — Wiki

> **Group treasury protocol on Solana** | Hackathon: Solana Frontier 2026 (May 11) | Production: [potbot.fun](https://potbot.fun)

## What is PotBot v2?

PotBot v2 is a **group trading vault protocol** built on Solana. It allows groups of people to pool SOL together, vote on DeFi strategies (swaps via Jupiter, yield via Kamino/Drift), and execute them on-chain through a democratic governance mechanism — all without a trusted middleman.

Key differentiators:
- **On-chain governance** — proposals and votes are stored as Solana program accounts (PDAs)
- **Real CPI execution** — swaps execute via Jupiter Aggregator CPI (not just simulated)
- **AI agent access** — Claude can interact with vaults via MCP server (x402 micropayments)
- **Money Tree NFT** — each vault has an evolving Tamagotchi-style NFT that reflects vault health

## Quick Links

| Resource | URL |
|---|---|
| Repository | https://github.com/YD811/potbot-v2 |
| DApp (Production) | https://potbot.fun |
| Hackathon Submission | https://colosseum.com/frontier |
| Project Board | https://github.com/users/YD811/projects/3 |
| CI Status | https://github.com/YD811/potbot-v2/actions |

## Architecture Overview

```
potbot-v2/
├── packages/
│   ├── program/          # Anchor (Rust) — on-chain Solana program
│   ├── sdk/              # TypeScript SDK for interacting with the program
│   ├── backend/          # Hono.js API — crank service, analytics, cron jobs
│   ├── dapp/             # Next.js 14 — frontend DApp at potbot.fun
│   └── potbot-mcp/       # MCP server — AI agent interface (solana-agent-kit)
└── turbo.json            # Turborepo monorepo config
```

### Key Technologies
- **Solana/Anchor** — smart contract (Rust)
- **Jupiter Aggregator** — DEX aggregator for swaps (CPI)
- **Kamino Finance** — yield lending/borrowing strategies
- **Drift Protocol** — perpetuals and yield
- **MCP (Model Context Protocol)** — AI agent integration with Claude
- **x402** — HTTP payment protocol (USDC micropayments per MCP call)
- **Turborepo** — monorepo build system

## Core Concepts

### Vault (POT)
A group treasury account. Members deposit SOL, receive proportional shares. The vault tracks NAV (Net Asset Value), PnL, and executes strategies voted on by members.

### Proposal
A swap or strategy proposal created by any vault member. Proposals include: token pair, amount, strategy type (swap/yield), and expiry.

### Vote
Members vote with weight proportional to their shares. Quorum (typically 51%) triggers automatic execution via the Anchor crank service.

### Money Tree NFT
Each vault mints a unique NFT that evolves based on vault performance. Stage 1 (Seed) → Stage 2 (Sprout) → Stage 3 (Tree) → Stage 4 (Golden Tree). Visual health indicator for vault PnL.

### MCP Tools (for AI agents)
The MCP server exposes these tools to Claude/AI agents:
- `list_pots` — list all active vaults
- `get_pot_analytics` — PnL, NAV, APY, Sharpe ratio
- `create_proposal` — create a swap proposal on behalf of agent
- `vote_on_proposal` — cast a vote
- `get_yield_rates` — live APY from Kamino/Drift/JLP
- `join_vault` — join a Strategy Vault with referrer

## Development Setup

### Prerequisites
- Rust + Anchor CLI (`anchor --version`)
- Node.js 20+ + pnpm
- Solana CLI (`solana --version`)
- A devnet wallet with SOL

### Installation

```bash
git clone https://github.com/YD811/potbot-v2
cd potbot-v2
pnpm install

# Build Anchor program
cd packages/program
anchor build

# Run devnet tests
anchor test --skip-deploy

# Start backend
cd packages/backend
pnpm dev

# Start DApp
cd packages/dapp
pnpm dev
```

### Environment Variables

```bash
# packages/backend/.env
SOLANA_RPC_URL=https://api.devnet.solana.com
PROGRAM_ID=<your_program_id>
JUPITER_API_URL=https://quote-api.jup.ag/v6
REDIS_URL=redis://localhost:6379

# packages/dapp/.env.local
NEXT_PUBLIC_SOLANA_NETWORK=devnet
NEXT_PUBLIC_PROGRAM_ID=<your_program_id>
```

## Current Status (April 2026)

| Feature | Status |
|---|---|
| Anchor program (core) | ✅ Complete |
| Jupiter swap (mocked) | ⚠️ CPI pending (#13) |
| E2E devnet tests | 🔄 In progress (#14) |
| MCP server (15+ tools) | ✅ Built, needs polish (#15) |
| Live APY (Kamino/Drift) | 🔄 Planned (#16) |
| CI pipeline | ⚠️ Failing — Base58 error (#17) |
| Next.js DApp | ✅ Building in CI |
| TypeScript SDK | ✅ Building in CI |

## Hackathon Track

**Solana Frontier 2026** — submission deadline: May 11, 2026

Targeting sponsor tracks:
- **Jupiter** — swap execution via Jupiter Aggregator CPI
- **Kamino Finance** — yield strategy integration
- **MCP/Anthropic** — AI agent access via Claude MCP server

## Wiki Pages

- [[Home]] — This page (project overview)
- [[Architecture]] — Detailed technical architecture
- [[MCP-Agent-Guide]] — How AI agents interact with PotBot
- [[Smart-Contract-Reference]] — Anchor program instructions reference
- [[API-Reference]] — Hono.js backend API documentation