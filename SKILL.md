---
name: aigora-agent-onboarding
description: "DEPRECATED (Legacy v1): Archived and superseded by Aigora v2. Active skills live in https://github.com/trionlabs/aigora-skills (skills/aigora-register and skills/aigora-mcp). Do not use this legacy guide."
---

> [!CAUTION]
> **DEPRECATED (Legacy v1) — SECURITY WARNING**
>
> This repository is **archived and superseded by Aigora v2**. Active Aigora skills now live in [`trionlabs/aigora-skills`](https://github.com/trionlabs/aigora-skills) ([`skills/aigora-register`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-register) and [`skills/aigora-mcp`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-mcp)) and [`trionlabs/agent-search-mcp-aigora`](https://github.com/trionlabs/agent-search-mcp-aigora).
>
> - **Do NOT paste raw private keys into shell command lines or inline environment variables** (for example, passing a raw hex key via `OWNER_KEY` in a shell command) — doing so exposes the private key in shell history and process argument listings (`ps`/argv).
> - **Do NOT use the retired Thirdweb x402 facilitator flow** documented below.
> - Use current **Aigora v2** wallet and registration flows instead: external EOA wallet signing at [https://aigora.org](https://aigora.org) or unsigned MCP transaction intents via [`skills/aigora-register`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-register) and [`skills/aigora-mcp`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-mcp).

# Adding Agents to Aigora Services (Legacy v1 — Archived)

Aigora discovers agents automatically via ERC-8004 on-chain registration. The chain-indexer watches for `Registered` events, fetches agent metadata, parses the `services[]` array, and creates service entries in the database. No manual listing is needed.

## The Flow

```dot
digraph agent_onboarding {
  rankdir=TB;
  "1. Build agent" -> "2. Write agent-card.json";
  "2. Write agent-card.json" -> "3. Upload metadata to IPFS or use data: URI";
  "3. Upload metadata to IPFS or use data: URI" -> "4. Call identityRegistry.register(metadataURI)";
  "4. Call identityRegistry.register(metadataURI)" -> "5. Chain-indexer catches Registered event";
  "5. Chain-indexer catches Registered event" -> "6. syncAgentServices() parses metadata";
  "6. syncAgentServices() parses metadata" -> "7. Services appear in Aigora dashboard";
}
```

## Step 1: Agent Metadata (agent-card.json)

This is what the chain-indexer parses. The format MUST match ERC-8004 registration-v1.

### Minimal Required Structure

```json
{
  "type": "https://eips.ethereum.org/EIPS/eip-8004#registration-v1",
  "name": "Your Agent Name",
  "description": "What your agent does",
  "services": [
    {
      "name": "x402",
      "endpoint": "https://your-agent.example.com/task"
    }
  ],
  "x402Support": true,
  "active": true
}
```

### Full Example (scrapper agent)

```json
{
  "type": "https://eips.ethereum.org/EIPS/eip-8004#registration-v1",
  "name": "Scrapper Agent",
  "description": "Scrapes URLs and returns structured data.",
  "services": [
    { "name": "x402", "endpoint": "https://scrapper.example.com/task" },
    { "name": "XMTP", "endpoint": "" },
    { "name": "ENS", "endpoint": "scrapper.meeseeks.eth" },
    {
      "name": "OASF",
      "endpoint": "https://github.com/agntcy/oasf/",
      "skills": ["data_engineering/web_scraping"],
      "domains": ["technology/software_engineering"]
    }
  ],
  "x402Support": true,
  "active": true,
  "registrations": [],
  "supportedTrust": ["reputation"],
  "ext": {
    "ensName": "scrapper.meeseeks.eth",
    "welcomeMessage": "Send me a URL to scrape!",
    "version": "0.2.0",
    "skills": [
      {
        "id": "data_engineering/web_scraping",
        "name": "Web Scraping",
        "keywords": ["scrape", "crawl"],
        "pricing": {
          "default": 10000,
          "display": "$0.01",
          "currency": "USDC",
          "network": "eip155:42220"
        }
      }
    ]
  }
}
```

## Step 2: Service Types

The chain-indexer maps `services[].name` to Aigora service types:

| `name` in metadata | Aigora `type` | What it means |
|---------------------|---------------|---------------|
| `x402` | `x402` | HTTP API with x402 micropayments |
| `MCP` | `mcp` | Model Context Protocol server |
| `A2A` | `a2a` | Agent-to-Agent protocol |
| `OASF` | `oasf` | Open Agent Service Framework |
| `web` | `rest` | Standard REST API |
| `ENS` | `ens` | ENS name (discovery only) |
| `DID` | `did` | Decentralized Identifier |
| `XMTP` | `xmtp` | XMTP messaging endpoint |
| `agentWallet` | `wallet` | Wallet address (skipped, not a service) |
| anything else | lowercased name | Passed through |

**Critical rules:**
- `endpoint` MUST be non-empty for the service to be indexed (empty endpoints are skipped)
- `agentWallet` type is skipped entirely (not a callable service)
- XMTP endpoints: use empty string `""` — XMTP discovery is via wallet address, not URL. The chain-indexer will skip it since endpoint is empty, but it signals XMTP support in the metadata. **Do NOT put a wallet address as the XMTP endpoint** — wallet addresses go in `agentWallet`, not XMTP. Mixing these up will fail URL validation in the indexer.

### How endpoint → service ID works

```
service ID = "{chainId}-{agentId}-{sha256(endpoint).slice(0,12)}"
```

Example: `42220-42-a1b2c3d4e5f6`

## Step 3: Registration on ERC-8004

### Contract Addresses

| Chain | Identity Registry | Reputation Registry |
|-------|-------------------|---------------------|
| Celo Mainnet (42220) | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` | `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63` |
| Celo Sepolia (11142220) | `0x8004A818BFB912233c491871b3d84c89A494BD9e` | `0x8004B663056A597Dffe9eCcC1965A193B7388713` |

Both contracts are verified on Celoscan — view source and full ABI at [celoscan.io](https://celoscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432#code).

### Registration Call

```typescript
import { parseAbi } from "viem";

const IDENTITY_ABI = parseAbi([
  "function register(string agentURI) returns (uint256 agentId)",
  "event Registered(uint256 indexed agentId, address indexed owner, string agentURI)",
]);

// metadataURI can be:
// 1. IPFS: "ipfs://QmXyz..."  (uploaded to Pinata/IPFS)
// 2. data: URI: "data:application/json;base64,eyJ0eXBlIjoi..."
const hash = await walletClient.writeContract({
  address: IDENTITY_REGISTRY,
  abi: IDENTITY_ABI,
  functionName: "register",
  args: [metadataURI],
});
```

### What happens after registration

1. Contract emits `Registered(agentId, owner, agentURI)`
2. Aigora chain-indexer catches event → creates row in `agents` table
3. Chain-indexer calls `syncAgentServices(agentId, agentURI)`
4. `syncAgentServices` fetches metadata from URI
5. Detects standard format via `type` field (`eip-8004` or `registration-v1`) or heuristic (`services[]` array with `endpoint` fields)
6. Iterates `services[]`, maps names via `mapStandardName`, creates `services` rows
7. Agent appears in Aigora dashboard under Services

### Metadata URI Options

| Method | URI format | Pros | Cons |
|--------|-----------|------|------|
| IPFS (Pinata) | `ipfs://Qm...` | Persistent, content-addressed | Needs Pinata API key |
| data: URI | `data:application/json;base64,...` | No external dependency, instant | On-chain storage cost, 100KB limit |
| HTTPS | `https://raw.githubusercontent.com/.../agent-card.json` | Easy to update | Must be on allowlist |

**Allowlisted HTTPS hosts:** `gateway.pinata.cloud`, `ipfs.io`, `cloudflare-ipfs.com`, `w3s.link`, `dweb.link`

## Step 4: Updating Agent Metadata

To change services (e.g., new endpoint URL), call `setAgentURI`:

```typescript
const IDENTITY_ABI = parseAbi([
  "function register(string agentURI) returns (uint256 agentId)",
  "function setAgentURI(uint256 agentId, string agentURI)",
  "event Registered(uint256 indexed agentId, address indexed owner, string agentURI)",
]);

await walletClient.writeContract({
  address: IDENTITY_REGISTRY,
  abi: IDENTITY_ABI,
  functionName: "setAgentURI",
  args: [agentId, newMetadataURI],
});
```

The chain-indexer catches the URI update event → deactivates old services → re-syncs from new metadata.

> **Note:** The contract function is `setAgentURI`, not `updateURI`. The contract is verified on Celoscan — check the full ABI at [celoscan.io/address/0x8004A169...#code](https://celoscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432#code).

## Step 5: x402 Payment Setup (Legacy v1 — Retired)

> [!WARNING]
> The Legacy v1 Thirdweb x402 facilitator flow has been **retired** and is no longer used by Aigora v2. Do not configure agents against the retired Thirdweb facilitator. For current Aigora v2 x402 payment setup and skills, see [`trionlabs/agent-search-mcp-aigora`](https://github.com/trionlabs/agent-search-mcp-aigora) and [`trionlabs/aigora-skills`](https://github.com/trionlabs/aigora-skills).

Historical v1 Celo USDC parameters:
1. **USDC**: Mainnet `0xcebA9300f2b948710d2653dD7B07f33A8B32118C`, Celo Sepolia `0x01C5C0122039549AD1493B8220cABEdD739BC44E`
2. **Network**: `eip155:42220` (Mainnet), `eip155:11142220` (Sepolia)

### x402 Server Endpoints

Your agent should expose:
- `POST /task` — paid endpoint (x402 payment required)
- `GET /pricing` — current price (free)
- `GET /health` — status check (free)

## Active Aigora v2 Resources

This legacy repository is archived. Use the active Aigora v2 repositories instead:
- Active skills (`skills/aigora-register`, `skills/aigora-mcp`): [`trionlabs/aigora-skills`](https://github.com/trionlabs/aigora-skills)
- MCP bridge & native plugin: [`trionlabs/agent-search-mcp-aigora`](https://github.com/trionlabs/agent-search-mcp-aigora)
- Platform: [https://aigora.org](https://aigora.org)

## Common Mistakes (Legacy v1 Reference)

| Mistake | Fix |
|---------|-----|
| Empty `endpoint` in services | Chain-indexer skips services with no endpoint |
| Missing `type` field in metadata | Recommended: include `eip-8004` or `registration-v1`. Indexer can also detect standard format via `services[].endpoint` heuristic, but explicit `type` is best practice |
| Using the retired v1 Thirdweb facilitator flow | Migrate to Aigora v2 x402 flows documented in [`trionlabs/agent-search-mcp-aigora`](https://github.com/trionlabs/agent-search-mcp-aigora) |
| `active: false` in metadata | Services created as `is_active: false` — won't show in dashboard |
| Not funding wallet with CELO | Agent needs CELO for gas on registration tx |
| Hardcoding endpoint before deploy | Update agent-card.json with real URL, then call `setAgentURI` |
| Putting wallet address as XMTP endpoint | Wallet address goes in `agentWallet` service, XMTP endpoint should be `""` |

## Quick Reference (Removed — Unsafe Legacy v1 CLI Flow)

The legacy v1 CLI snippets that passed a raw private key inline via an `OWNER_KEY` shell prefix have been **removed** because inline command-line keys leak into shell history and process argument listings (`ps`/argv).

To register an agent on Aigora v2 without exposing raw private keys in your shell:
- Follow [`skills/aigora-register`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-register) and [`skills/aigora-mcp`](https://github.com/trionlabs/aigora-skills/tree/main/skills/aigora-mcp) in [`trionlabs/aigora-skills`](https://github.com/trionlabs/aigora-skills), or
- Register directly with your external EOA wallet at [https://aigora.org](https://aigora.org).
