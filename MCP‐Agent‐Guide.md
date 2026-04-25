# MCP Agent Guide — PotBot v2

> This guide explains how AI agents (Claude, etc.) interact with PotBot v2 vaults via the MCP server.

## Overview

The `apps/potbot-mcp` package implements a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server built on [solana-agent-kit](https://github.com/sendaifun/solana-agent-kit). It allows AI agents like Claude to autonomously interact with PotBot vaults on behalf of users.

**Key capability:** An AI agent can analyze market conditions, recommend strategies, create proposals, and vote — all on-chain, with micropayments via x402 (USDC).

## Quick Start for AI Agents

### 1. Connect to MCP Server

```json
{
  "mcpServers": {
    "potbot": {
      "command": "npx",
      "args": ["-y", "@potbot/mcp-server"],
      "env": {
        "POTBOT_API_URL": "https://api.potbot.fun",
        "WALLET_PRIVATE_KEY": "<agent-wallet-key>",
        "SOLANA_NETWORK": "mainnet-beta"
      }
    }
  }
}
```

### 2. Available Tools

| Tool | Description | Requires Payment |
|------|-------------|-----------------|
| `list_pots` | List all active vaults with analytics | No |
| `get_pot_analytics` | PnL, NAV, APY, Sharpe for a vault | No |
| `get_yield_rates` | Live APY from Kamino/Drift/JLP | No |
| `create_proposal` | Create a swap proposal in a vault | Yes (0.001 USDC) |
| `vote_on_proposal` | Vote yes/no on a proposal | Yes (0.001 USDC) |
| `join_vault` | Join a Strategy Vault | Yes (0.01 USDC) |
| `get_vault_members` | List vault members and shares | No |
| `execute_proposal` | Manually trigger execution (if quorum) | Yes (0.005 USDC) |

### 3. x402 Micropayments

Write operations require USDC micropayments via the x402 protocol. The agent's wallet must hold mainnet USDC.

```
Header: X-402-Payment: <payment-token>
Cost: 0.001 USDC per write operation
```

## Example Agent Workflows

### Workflow 1: Autonomous DeFi Strategy

```
Agent: list_pots()
→ Returns: [{ id: "pot_abc123", tvl: 1.5 SOL, members: 4, apy: 8.2% }]

Agent: get_yield_rates()
→ Returns: { kamino_usdc: 12.4%, drift_sol: 8.9%, jlp: 15.2% }

Agent: create_proposal({
  pot_id: "pot_abc123",
  action: "swap",
  from_token: "SOL",
  to_token: "USDC",
  amount: 0.5,
  reason: "Rotate to USDC to capture 12.4% Kamino yield"
})
→ Returns: { proposal_id: "prop_xyz789", status: "open" }

Agent: vote_on_proposal({
  proposal_id: "prop_xyz789",
  vote: "yes",
  reason: "APY differential justifies rotation"
})
→ Returns: { votes_for: 3, votes_against: 0, quorum: 51% }
```

### Workflow 2: Portfolio Monitoring

```
Agent: get_pot_analytics({ pot_id: "pot_abc123" })
→ Returns: {
    nav: 1.52 SOL,
    pnl_24h: +2.3%,
    pnl_7d: +8.1%,
    sharpe_ratio: 1.84,
    current_strategy: "JLP",
    money_tree_stage: 2
  }
```

## CLAUDE.md Integration

For maximum AI agent effectiveness, add a `CLAUDE.md` file at the repo root:

```markdown
# Claude Configuration for potbot-v2

## Project Context
PotBot v2 is a Solana group treasury protocol. When working on this repo:
- Always check Issue #17 first (CI is failing — fix anchor build)
- Prioritize Issue #13 (Jupiter swap CPI — hackathon blocker)
- Hackathon deadline: May 11, 2026

## MCP Tools Available
When running with MCP enabled, you can interact with live vaults:
- Use `list_pots` to see active vaults
- Use `get_pot_analytics` before any strategy recommendation
- Always explain reasoning before creating proposals

## Architecture
See: packages/program/programs/ for Anchor program
See: apps/potbot-mcp/ for MCP server tools
```

## Security Considerations

- **Agent wallets should be dedicated** — don't use your main Solana wallet for agent operations
- **Minimum permissions** — agents should only have access to the specific vaults they're managing
- **Proposal limits** — the MCP server enforces max 1 SOL per proposal (configurable)
- **Human oversight** — proposals require quorum vote, so agents cannot execute unilaterally

## Development & Testing

```bash
# Run MCP server locally
cd apps/potbot-mcp
pnpm dev

# Test with Claude Desktop
# Add to claude_desktop_config.json:
{
  "mcpServers": {
    "potbot-dev": {
      "command": "tsx",
      "args": ["apps/potbot-mcp/src/index.ts"],
      "env": {
        "POTBOT_API_URL": "http://localhost:3001",
        "SOLANA_NETWORK": "devnet"
      }
    }
  }
}
```

## Related

- [[Home]] — Project overview
- Issue [#15](https://github.com/YD811/potbot-v2/issues/15) — MCP server improvements
- [MCP Documentation](https://modelcontextprotocol.io)
- [solana-agent-kit](https://github.com/sendaifun/solana-agent-kit)