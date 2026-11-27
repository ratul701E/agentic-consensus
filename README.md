# Agentic Consensus

A NestJS-based decentralized blockchain node prototype implementing **Agentic Consensus** — combining Verifiable Random Function (VRF) weighted leader selection, Verifiable Delay Function (VDF) timekeeping, Proof-of-Stake/Reputation/Capacity scoring, BullMQ-backed node performance analysis, and Socket.IO peer-to-peer networking.

---

## Key Features

- **VRF Weighted Leader Selection (`ProofKitService`)**: Computes a SHA-256 VRF random seed from connected node addresses and the current epoch, then deterministically schedules 6 slots per epoch weighted by:
  - **Stake**: `40%`
  - **Capacity Score**: `40%`
  - **Reputation**: `20%`
- **Epoch & Slot Management (`EpochService`)**: Automatically creates a new epoch and slot schedule every minute (requires at least 2 connected nodes).
- **Verifiable Delay Function (`VdfService`)**: Runs sequential SHA-256 hash iterations (`HASHES_PER_TICK`) every second to maintain a verifiable logical clock, syncing the latest tick from peers upon connecting to the seed server.
- **Block Production & Merkle Trees (`BlockService`)**: Every 10 seconds, the designated slot leader validates mempool transactions, builds a SHA-256 Merkle root, persists the block to MongoDB, clears included transactions from the mempool, and broadcasts the block to peers.
- **Agentic Node Performance Scoring (`AgentService` + BullMQ)**: Queues system performance analysis jobs every 5 seconds via Redis/BullMQ to compute and update the node's `capacityScore` in MongoDB (with `SysInfoService` hardware metrics and Ollama `llama3.2` integration support).
- **P2P Mesh & Seed Discovery (`P2pClientGateway`, `P2pGateway`)**: Uses Socket.IO to register with a seed server, discover peers, and broadcast `new_transaction`, `new_block`, and `notify_explorer` events.
- **AI & RAG Integrations**: Includes `OpenaiAgentModule`, `DeepseekAgentModule`, and a Python/Ollama (`mistral`) RAG transaction analysis script (`src/modules/rag/rag.py`).

---

## Architecture Overview

```text
Seed Server (SEED_SERVER_ADDRESS)
       │
       ▼  (Socket.IO discovery)
P2pClientGateway ──► emits "seed_connected" ──► VdfService (syncs latest tick & runs SHA-256 VDF)
       │
       ├──► EpochService (every 1m: VRF seed + 6-slot weighted leader schedule)
       ├──► AgentService + BullMQ/Redis (every 5s: system metrics -> capacityScore)
       └──► BlockService (every 10s: slot leader validates mempool -> Merkle root -> MongoDB -> P2P broadcast)
```

---

## Tech Stack

- **Framework**: NestJS 10 (TypeScript)
- **Database**: MongoDB via Mongoose (`@nestjs/mongoose`)
- **Queue / Cache**: Redis + BullMQ (`@nestjs/bullmq`)
- **P2P / Realtime**: Socket.IO (`@nestjs/websockets`, `socket.io-client`)
- **Scheduling & Events**: `@nestjs/schedule`, `@nestjs/event-emitter`
- **Cryptography**: Node `crypto` (SHA-256), `@noble/post-quantum`, `@noble/hashes`, `elliptic`, `mlkem`
- **AI / RAG**: `openai`, Ollama (`mistral` / `llama3.2` via `src/modules/rag/rag.py` and `requirements.txt`)

---

## Prerequisites

- **Node.js** (v20+ recommended)
- **pnpm** (or `npm`)
- **MongoDB** running locally or remotely
- **Redis** running locally or remotely (required for BullMQ queues)
- **Seed Server** running at `SEED_SERVER_ADDRESS` (needed for multi-node peer discovery and epoch creation)
- **Python 3 + Ollama** *(optional, only required for `/rag/submit-transaction`)*

---

## Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd agentic-consensus
   ```

2. **Install Node.js dependencies**

   ```bash
   pnpm install
   ```

3. **Install Python dependencies** *(optional, for the RAG module)*

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Copy `.env.example` to `.env` and update values as needed:

   ```bash
   cp .env.example .env
   ```

   | Variable | Description | Default / Example |
   | --- | --- | --- |
   | `PORT` | HTTP and WebSocket port for this node | `4005` (falls back to `3000`) |
   | `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/agentic-consensus` |
   | `REDIS_HOST` | Redis host for BullMQ | `localhost` |
   | `REDIS_PORT` | Redis port for BullMQ | `6379` |
   | `SEED_SERVER_ADDRESS` | Seed server URL for P2P discovery | `http://192.168.31.47:4000` |
   | `HASHES_PER_TICK` | SHA-256 iterations per VDF tick | `100` |
   | `DEEPSEEK_API_KEY` | DeepSeek API key | `deepseek-api-key` |
   | `GEMINI_API_KEY` | Gemini API key | `gemini-api-key` |
   | `SHOW_VDF_TICK` | Enable VDF tick debug logs | `false` |
   | `SHOW_EPOCH_LOG` | Enable epoch/slot creation logs | `false` |
   | `SHOW_AGENT_PERFORMANCE_ANALYSIS_LOG` | Enable performance analyzer logs | `false` |
   | `SHOW_BLOCK_CEATION_LOG` | Enable block creation logs | `true` |

---

## Running the App

```bash
# Development (watch mode)
pnpm run dev

# Standard start
pnpm run start

# Debug mode
pnpm run start:debug

# Build & run production
pnpm run build
pnpm run start:prod
```

On startup, the node binds to your local non-internal IPv4 address (`getLocalIp()`) on `PORT`, generates its SHA-256 node address, initializes its `NodeInfo` record in MongoDB, and connects to the configured seed server.

---

## Testing & Code Quality

```bash
# Unit tests
pnpm run test

# Watch mode
pnpm run test:watch

# Test coverage
pnpm run test:cov

# End-to-end tests
pnpm run test:e2e

# Lint & fix
pnpm run lint

# Format code with Prettier
pnpm run format
```

---

## API Reference

### Node & System Info
- `GET /` — Health / hello endpoint (`AppController`)
- `GET /info` — Returns this node's `NodeInfo` (address, network address, stake, reputation, capacityScore)
- `GET /sys-info` — Returns host hardware/OS metrics (CPU, memory, disk, network interfaces, load average)
- `GET /vdf/get-latest-tick` — Returns the current VDF clock tick hash

### Blockchain
- `GET /blockchain` — Returns the full blockchain (accepts optional `count` in body)
- `POST /blockchain` — Inserts a sample genesis/test block
- `GET /blockchain/blocks/:number?` — Returns all blocks or the last `:number` blocks
- `GET /blockchain/last` — Returns the latest block
- `GET /blockchain/block/number/:number` — Returns a block by block number
- `GET /blockchain/block/hash/:hash` — Returns a block by block hash
- `GET /blockchain/transaction` — Returns all transactions across all blocks
- `GET /blockchain/total-transaction` — Returns total transaction count

### Transactions & Mempool
- `POST /transaction` — Adds a `TransactionDTO` to the mempool and broadcasts it to peers
- `DELETE /transaction` — Removes a transaction from the mempool
- `GET /transaction/balance/:address` — Computes token balance for a public key
- `GET /transaction/:transactionHash` — Finds a transaction by hash
- `GET /transaction/key/:key` — Lists all transactions involving a public key

### AI & RAG
- `POST /openai-agent` — Sends `{ "message": "..." }` to `OpenaiAgentService`
- `GET /openai-agent` — Test endpoint for `OpenaiAgentService`
- `POST /rag/submit-transaction` — Evaluates `{ "sender", "receiver", "amount" }` against MongoDB history via `rag.py` and Ollama (`mistral`)

### P2P WebSocket Events (Socket.IO)
- `new_transaction` — Broadcasts/receives mempool transactions between peers
- `new_block` — Broadcasts/receives newly produced blocks between peers
- `notify_explorer` — Emits block update notifications for connected explorers

---

## Project Structure

```text
src/
├── Class/                  # Shared classes (LLM wrapper)
├── contexts/               # System prompts/contexts for LLM agent scoring
├── dtos/                   # Data transfer objects (block, mempool, transaction)
├── jobs/                   # BullMQ queue enums & PerformanceAnalyzer worker
├── logger/                 # Custom NestJS logger
├── middlewares/            # HTTP request logger middleware
├── modules/
│   ├── block/              # Cron-based slot-leader block production & Merkle tree
│   ├── blockchain/         # Blockchain queries & persistence
│   ├── chain/              # Chain module scaffolding
│   ├── database/           # MongoDB helpers for mempool & blockchain
│   ├── deepseek-agent/     # DeepSeek agent module
│   ├── info/               # Node identity, stake, reputation & address initialization
│   ├── openai-agent/       # OpenAI agent module
│   ├── p2p-client/         # Seed server & peer Socket.IO client gateway
│   ├── p2p-server/         # Socket.IO server gateway for peer & explorer broadcasts
│   ├── rag/                # Python + Ollama RAG transaction validator
│   ├── sys-info/           # OS/hardware metrics collector
│   ├── transaction/        # Mempool management, balance lookup & DCL token validation
│   └── vdf/                # SHA-256 Verifiable Delay Function clock
├── programs/               # On-chain program enums & transferDclToken logic
├── schemas/                # Mongoose schemas (Blockchain, Epoch, Slot, Mempool, NodeInfo)
├── services/
│   ├── agent/              # BullMQ cron & node capacityScore updater
│   ├── epoch/              # Epoch & slot lifecycle management
│   ├── internal-event-emitter/ # EventEmitter2 wrapper
│   ├── proof-kit/          # VRF seed & weighted leader schedule generator
│   └── redis-service/      # Redis service module
├── app.module.ts           # Root module (Mongoose, BullMQ, Schedule, EventEmitter)
└── main.ts                 # Bootstrap & local IP binding
```

---

## License

This project is currently `UNLICENSED` (private), as specified in `package.json`.
