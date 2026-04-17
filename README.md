# HypurrQuant — AI-Native DeFi Operating System

> **"The AI doesn't hold your keys. It holds your intent."**

---

## The Problem

DeFi has three fundamental problems:

### 1. Fragmentation
Multi-chain, multi-protocol environments scatter both information and execution. Users must manually hunt across chains, DEXes, and pools to find opportunities — then navigate each protocol's different interface to act. Both **reading** and **writing** are fragmented.

### 2. Trust Risk
Giving your private key to an AI agent is unacceptable. Existing AI agent services follow an "execute first, report later" model. The AI fires transactions, then tells you what happened. But on-chain transactions are irreversible. One unexpected behavior and your assets are gone.

### 3. Existing AI Agents Aren't Real Agents
Current AI DeFi services execute pre-defined static tools one at a time. They can't compose multiple tools into a dynamic workflow based on user intent. An agent doesn't just hand you ingredients — it **cooks the meal**. What exists today is a glorified CLI with an LLM wrapper.

---

## Our Solution

We built a system inspired by how modern AI coding tools work (Claude Code, Cursor, etc.):

```
Claude Code:    OS Runtime    +  LLM API  +  MCP Tools
HypurrQuant:    Browser JS    +  LLM API  +  Server API (MCP)
```

One shift in runtime changes everything. In an OS runtime, the AI *could* access your private key — security depends on permission design. In a browser runtime, the AI *structurally cannot* — wallet signing is enforced by the browser itself. **We didn't design security. The browser runtime enforces it.**

This architectural shift enables three things:

### 1. Unified Decision Environment
The AI lives **inside** the DeFi app, not on a separate platform. Users see real data while receiving AI analysis simultaneously. No more choosing between "browse manually" or "trust the AI blindly."

### 2. Signing Authority Separation
On-chain transactions have three stages: **build → sign → submit**.

```
AI requests transaction construction from the server
  → Server builds TX via unified protocol interface
    → AI explains the transaction to the user
      → User decides whether to execute
        → Private key never leaves the browser
```

The AI can **plan** but cannot **execute**. The user holds the final authority.

### 3. Dynamic Pipeline Composition
The AI has high freedom within a bounded system. It can only compose operations within pre-defined execution contracts (Pipeline Stages) — this is the **harness**. The system defines **what** the AI can do; the AI decides **how** to combine them based on user intent.

This works because we've already unified read/write operations across dozens of chains and hundreds of protocols into **a single interface**. Humans and AI use the same tools.

---

## Privacy by Architecture — Step by Step

### Step 1 — Query: AI reads public data via Browser

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant AI
    participant Server

    User->>Browser: "Best USDC pool on Base?"
    Browser->>AI: forward message
    AI->>Browser: tool_call: get_pools(chainId=8453)
    Browser->>Server: GET /pools?chainId=8453
    Server-->>Browser: Pool[] (public data)
    Browser->>AI: tool_result: Pool[]
    AI-->>User: "USDC-ETH, 42% APR"

    Note over Server: ❌ No auth required<br/>❌ No wallet address<br/>❌ Doesn't know who asked
```

### Step 2 — Plan: AI composes pipeline, Server validates structure only

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant AI
    participant Server

    User->>Browser: "Mint LP and farm it"
    Browser->>AI: forward message

    Note over AI: Reasons: swap → mint → farm<br/>Server sees none of this

    AI->>Browser: tool_call: compose_pipeline([swap, mint, farm])
    Browser->>Server: POST /pipeline/resolve
    Note over Browser,Server: Sends: atom names + pool params<br/>Does NOT send: wallet, identity, strategy
    Server-->>Browser: ResolvedPipeline (step list)
    Browser->>AI: tool_result: { pipelineId, summary }
    AI-->>User: "Ready: Swap → Mint → Farm (7 steps)"

    Note over Server: ✅ Receives: "mint", pool address, amounts<br/>❌ No wallet address<br/>❌ No user identity<br/>❌ No idea why user wants this
```

### Step 3 — Build TX: Server returns raw calldata

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant AI
    participant Server

    User->>Browser: clicks "Execute"
    Browser->>Server: POST /build-step { atom: "mint", config }
    Note over Browser,Server: config = pool address + amounts<br/>No wallet address needed
    Server-->>Browser: { to: "0xPool", data: "0xCalldata" }

    Note over Server: Server is a pure function:<br/>f(atom, poolParams) → calldata<br/>❌ Doesn't know who will sign<br/>❌ Doesn't know wallet address
```

### Step 4 — Sign & Submit: Server is not involved

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Chain as Blockchain

    Browser->>User: "Sign this transaction?"
    User->>Browser: signs with wallet (private key)
    Browser->>Chain: broadcast TX

    Note over Browser: 🔑 Private key exists ONLY here
    Note over Chain: TX goes directly to chain

    Chain-->>Browser: TX confirmed ✅
    Browser-->>User: "Success!"

    Note right of Chain: Server is completely absent.<br/>No key. No signature. No TX hash.
```

### Who Knows What

| Data | Browser | AI (LLM) | Server |
|------|---------|----------|--------|
| Private Key | ✅ | ❌ Never | ❌ Never |
| Wallet Address | ✅ | ⚠️ tool params | ❌ Not stored |
| Chat History | ✅ localStorage | ⚠️ context window | ❌ Never |
| Trading Strategy | ✅ | ⚠️ reasons about it | ❌ Never |
| Pool Data | ✅ cached | ✅ via tools | ✅ provides |
| TX Calldata | ✅ receives | ❌ | ✅ builds |
| TX Signature | ✅ signs | ❌ | ❌ |

> **With NEAR AI TEE**: ⚠️ → ✅ protected. Even the AI provider cannot read user prompts or tool results. The last trust surface is eliminated.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  BROWSER (User's Machine)                                   │
│                                                             │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────┐ │
│  │  DeFi UI │  │  AI Chat UI  │  │  Wallet (Private Key) │ │
│  │          │  │              │  │  Signs TX only when    │ │
│  │  Pools   │  │  "Mint LP    │  │  user approves        │ │
│  │  Charts  │  │   and farm   │  │                       │ │
│  │  Data    │  │   on Base"   │  │  Key NEVER leaves     │ │
│  └────┬─────┘  └──────┬───────┘  └───────────┬───────────┘ │
│       │               │                      │             │
│       │    ┌──────────────────────┐           │             │
│       └───>│  Browser Tool       │<──────────┘             │
│            │  Registry (27 tools)│                          │
│            │                     │  Reads store state       │
│            │  - get_pools        │  Builds TX calldata      │
│            │  - compose_pipeline │  Signs via wallet        │
│            │  - prepare_mint_tx  │                          │
│            └─────────┬──────────┘                          │
│                      │ SSE (tool_call / tool_result)        │
└──────────────────────┼──────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│  SERVER (Stateless Function Layer)                           │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  LLM Gateway│  │  Pipeline   │  │  Multi-Chain Data    │ │
│  │  (SSE Proxy)│  │  Resolver   │  │  Aggregator          │ │
│  │             │  │             │  │                      │ │
│  │  Forwards   │  │  Validates  │  │  4 DEXes × 9 chains  │ │
│  │  messages   │  │  atom       │  │  = unified interface │ │
│  │  only       │  │  recipes    │  │                      │ │
│  └─────────────┘  └─────────────┘  └──────────────────────┘ │
│                                                              │
│  The server is a FUNCTION.                                   │
│  It knows nothing about the user.                            │
│  No wallet addresses. No chat history. No strategies.        │
└──────────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Browser is the runtime** — All user data, keys, and execution happen client-side
2. **Server is a function** — Stateless, identity-blind, no chat history, no wallet addresses
3. **AI plans, user executes** — AI composes intent; user approves each transaction
4. **Single interface for human and AI** — Same abstractions power both the UI and the AI tools

---

## How the AI Agent Works

### Tool System: 27 MCP Tools

The AI has access to 27 tools organized into 6 categories:

| Category | Tools | Purpose |
|----------|-------|---------|
| **Query** | `get_pools`, `get_pool_detail`, `get_tick_data`, `get_volume_data`, `get_tokens`, `get_token_detail`, `get_token_prices`, `get_positions` | Read on-chain data |
| **Wallet** | `get_wallet_status`, `get_enriched_balances`, `get_token_balances`, `get_cached_balances`, `refresh_balances` | Read user state |
| **Calculate** | `calculate_deposit_amounts`, `calculate_optimal_range`, `calculate_token_ratio`, `calculate_swap_plan`, `calculate_tick_range`, `calculate_range_for_ratio` | Math for LP operations |
| **Quote** | `get_swap_quote` | Aggregator price quotes |
| **TX Build** | `prepare_swap_tx`, `prepare_mint_tx`, `prepare_remove_tx`, `prepare_stake_tx`, `prepare_unstake_tx`, `prepare_claim_tx` | Build single transactions |
| **Pipeline** | `compose_pipeline` | Compose multi-step workflows |

### The Pipeline: What Makes This a Real Agent

The `compose_pipeline` tool is the core differentiator. Instead of executing one tool at a time, the AI **composes a recipe** of multiple atomic operations:

```
User: "I want to provide liquidity for USDC-ETH on Base and start farming"

AI thinks:
  1. User needs a swap (rebalance tokens to match pool ratio)
  2. Then mint LP position
  3. Then stake for farming rewards

AI calls compose_pipeline:
  stages: [
    { atom: 'swap',  params: { tokenIn: USDC, tokenOut: ETH, ... } },
    { atom: 'mint',  params: { poolAddress: 0x..., amounts: ... } },
    { atom: 'farm',  params: { poolAddress: 0x... } }
  ]
```

**Available Atoms** (composable building blocks):

| Atom | Operation |
|------|-----------|
| `swap` | Token swap (via aggregator) |
| `mint` | Create LP position |
| `farm` | Stake LP NFT for rewards |
| `remove` | Remove liquidity |
| `claim` | Claim fees / farming rewards |
| `increase` | Add liquidity to existing position |
| `unstake` | Unstake from farm |
| `restake` | Re-stake position |

### Pipeline Lifecycle

```
1. COMPOSITION — AI analyzes user intent, calls query + calculation tools, composes recipe
2. RESOLUTION  — Server validates atom params, resolves into concrete steps for UI
3. APPROVAL    — Browser shows execution plan, user sees every step before signing
4. EXECUTION   — For each step: server builds TX calldata → user signs → broadcast to chain
```

**The user sees and approves every step before any transaction is signed.**

### Execution Flow

```
     AI composes recipe
            │
            ▼
  ┌─────────────────────┐
  │  Server validates    │   Schema validation only.
  │  recipe & resolves   │   No execution.
  │  into steps          │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │  Browser shows       │   User sees every step:
  │  execution plan      │   "Approve USDC → Swap → Approve LP → Mint → Farm"
  │  to user             │
  └──────────┬──────────┘
             │
       User approves?
        /          \
      No            Yes
       │             │
    Cancel      Execute step-by-step
                     │
                Each step = 1 wallet signature
                     │
                  Success
```

---

## Technical Architecture

### Frontend (`apps/web`)

**Framework**: Next.js 14 (App Router), React, TypeScript, Tailwind CSS

**State Management** — Zustand stores with session-scoped isolation:
- `useAgentStore` — Chat state, per-session message isolation
- `useAccountStore` — Wallet connection, chain, execution
- `usePoolStore` — Pool data cache
- `useTokenBalanceStore` — Token balances
- `useTokenPriceStore` — Price cache

**AI Chat System**:
- Chat UI with streaming responses
- Browser-native tool execution (27 handlers)
- Session management with localStorage persistence
- SSE connection for real-time tool call delegation

**Message Persistence** — Chat history lives entirely in browser localStorage. The server stores **zero message content**.

```
Browser localStorage (SSOT)
├─ agent_sessions          → SessionMetadata[]
├─ agent_messages_{id}     → AgentMessage[]
└─ agent_active_session    → sessionId

Server MongoDB (metadata only)
└─ agent_sessions → { id, title, createdAt }   ← No message content
```

### Backend (`apps/server`)

**Framework**: NestJS 11, TypeScript, MongoDB, Redis

The server is a **message relay**, not a participant:

```
Server does:
  1. Forward user message to LLM (subprocess)
  2. Relay tool_call events to browser via SSE
  3. Relay tool_result from browser back to LLM
  4. Stream text responses to browser
  5. Validate pipeline recipes + build TX calldata

Server DOES NOT:
  - Store message content
  - Read or interpret tool results
  - Know user's wallet address
  - Access private keys
  - Make trading decisions
```

**API Endpoints**:

```
POST   /api/v1/agent/chat              # SSE streaming chat
POST   /api/v1/agent/tool-result       # Browser → Server tool result
POST   /api/v1/agent/sessions          # Create session
GET    /api/v1/agent/sessions          # List sessions
DELETE /api/v1/agent/sessions/:id      # Delete session

POST   /api/v1/pipeline/resolve        # Validate + resolve pipeline recipe
POST   /api/v1/pipeline/build-step     # Build TX calldata for a step
POST   /api/v1/pipeline/complete-step  # Post-TX effects
```

### MCP Server

The MCP server registers all 27 tools with schema validation. It runs as a subprocess and delegates execution to the NestJS backend. **Schema is the SSOT** — the browser never sends tool schemas; the LLM reads them directly from the MCP server.

### Shared Core (`@hq/core`)

React-free TypeScript library used by both frontend and backend. Contains protocol abstractions, pipeline engine, token registry, and multi-chain utilities. All 4 DEXes expose identical operations through a unified adapter interface — adding a new DEX requires implementing one interface.

---

## Security Model

### Key Separation

```
┌─ Browser ──────────────────────┐
│  Private Key (wallet)          │ ← NEVER leaves browser
│  Signed TX (user approval)     │ ← Each TX requires explicit signature
│  Chat History (localStorage)   │ ← NEVER sent to server
│  Portfolio State (Zustand)     │ ← Read by tools, not by server
└────────────────────────────────┘

┌─ Server ───────────────────────┐
│  LLM API Key (env)             │ ← For LLM inference
│  RPC Keys (env)                │ ← For on-chain reads
│  MongoDB (sessions metadata)   │ ← No message content
│  NO wallet addresses stored    │
│  NO private keys               │
│  NO chat content               │
└────────────────────────────────┘
```

### What the Server Cannot Do

| Action | Possible? | Why |
|--------|-----------|-----|
| Execute transactions | **No** | No access to private keys |
| Read chat history | **No** | Stored in browser localStorage |
| Know user's wallet | **No** | Only passed as tool params, not stored |
| Impersonate user | **No** | No session tokens for wallet |
| Access user portfolio | **No** | State lives in browser Zustand |

### What the AI Cannot Do

| Action | Possible? | Why |
|--------|-----------|-----|
| Sign transactions | **No** | Wallet is browser-only |
| Execute without approval | **No** | Pipeline requires user click |
| Access private keys | **No** | Keys in wallet, not in AI context |
| Compose outside atoms | **No** | Pipeline schema validates atoms |
| Skip steps | **No** | Each step = 1 wallet signature |

---

## NEAR AI TEE Integration

### Why TEE Matters for This Architecture

Our architecture already separates concerns:
- **Browser** holds keys and user data
- **Server** is a stateless function layer
- **LLM** processes user intent

The remaining trust surface is the **LLM provider**. The AI sees:
- User's financial questions and strategies
- Portfolio composition (via tool results)
- Trading intent (via composed pipelines)

**With NEAR AI's TEE-protected inference**, this data is cryptographically isolated:

```
BEFORE (trust-based):
  User prompt → LLM API (provider can read) → Response

AFTER (TEE-verified):
  User prompt → TEE Enclave (cryptographically sealed) → Response
  Provider cannot access prompts, tool results, or strategies
  Attestation proves exact model version processed the data
```

### What This Enables

1. **Institutional DeFi**: Fund managers can use AI for LP strategy without exposing alpha to the AI provider
2. **Verifiable Advice**: Attestation proves which model version generated the recommendation
3. **Zero-Knowledge Strategy**: The server doesn't know user identity, the AI provider doesn't know user intent — true privacy by architecture + cryptography

```
CURRENT trust surface:
  ✅ Keys safe (browser)
  ✅ Server blind (stateless)
  ⚠️  LLM provider sees prompts + tool results

WITH TEE:
  ✅ Keys safe (browser)
  ✅ Server blind (stateless)
  ✅ LLM inference in TEE (provider cannot read prompts)
  ✅ Attestation proves model integrity
```

**Result**: Full privacy stack — no single party (including us) can see user's financial strategy, portfolio, or trading intent.

---

## What We Built

### Coverage

| Metric | Count |
|--------|-------|
| DEXes integrated | 4 (KittenSwap, Ramses, Nest, Hybra) |
| Chains supported | 9 |
| Pools indexed | 2,686 |
| MCP Tools | 27 |
| Pipeline Atoms | 8 |

### Supported DEXes

| DEX | Protocol | Chain | Farm Mechanism |
|-----|----------|-------|----------------|
| KittenSwap | Algebra Integral | Arbitrum | farmingCenter |
| Ramses | UniswapV3 + ve(3,3) | Arbitrum | gauge |
| Nest | Algebra Integral + ve(3,3) | Sonic | gauge |
| Hybra | Velodrome-style | Sonic | gauge |

### LP Management Features

- **Pool Discovery**: Multi-chain pool search with TVL, APR, volume ranking
- **Position Analysis**: Tick distribution, liquidity depth, price range visualization
- **Mint Wizard**: Guided LP creation (Lite mode for beginners, Pro for advanced)
- **Portfolio**: Real-time PnL tracking across all chains
- **Farming**: Stake/unstake/claim across different farm mechanisms

### AI Agent Capabilities

- Natural language pool search and comparison
- Optimal range calculation based on historical data
- Deposit amount optimization (minimize leftover tokens)
- Full LP lifecycle via pipeline: swap → mint → farm → claim → remove
- Multi-step transaction composition with user approval at every step

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14, React, TypeScript, Tailwind CSS |
| State | Zustand (session-scoped), TanStack React Query |
| Web3 | Viem, Privy (auth), ZeroDev (Account Abstraction) |
| Charts | TradingView Lightweight Charts |
| Backend | NestJS 11, MongoDB, Redis |
| AI | OpenAI-compatible SDK (NEAR AI), MCP |
| Shared | `@hq/core` — React-free TypeScript (viem, zod) |
| Monorepo | pnpm workspace |

---

## Team

**Solo developer** — full-stack DeFi + AI integration, from smart contract ABI encoding to AI pipeline composition.

---

## Links

- **Live App**: [app.hypurrquant.com](https://app.hypurrquant.com)
- **Landing**: [hypurrquant.com](https://hypurrquant.com)

---

## License

Proprietary. Built for NEAR AI Hackathon 2025.
