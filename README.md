# MEMORA AI

**A persistent-memory and agentic AI platform built around contextual recall, memory evolution, and controlled task execution.**

MEMORA AI explores how an assistant can retain useful context across conversations and use that context to plan and carry out multi-step tasks with explicit safeguards.

The project combines a long-term memory engine, hybrid retrieval, a relationship graph, and a checkpointed agent workflow in a web application.

## Core capabilities

### Long-term memory
- Extracts candidate memories from conversations for persistent storage.
- Stores 1024-dimensional embeddings in PostgreSQL using `pgvector`.
- Combines semantic vector retrieval with PostgreSQL full-text search using Reciprocal Rank Fusion (RRF).
- Tracks memory confidence and lifecycle changes, including decay, reinforcement, contradiction handling, and archival.
- Connects related memories through typed relationships such as `SUPPORTS`, `CONTRADICTS`, `EXTENDS`, and `RELATION`.
- Supports memory consolidation, context-aware retrieval, and explanations of memory decisions.

### Agent execution
- Converts user goals into dependency-aware execution plans represented as directed acyclic graphs (DAGs).
- Validates plans before execution, including dependencies and registered tools.
- Runs independent steps in parallel waves.
- Persists task state and step checkpoints in PostgreSQL.
- Uses bounded execution requests, leases, and fencing tokens to coordinate workers and recover interrupted tasks.
- Pauses sensitive operations for explicit human approval using one-time HMAC-SHA256 approval tokens.
- Records execution transitions in an audit trail.

### Eight application workspaces
1. **Chat** — conversation with memory-grounded context.
2. **Memory Explorer** — search and manage stored memories.
3. **Agent** — create tasks and follow their execution.
4. **Intelligence Graph** — explore relationships between memories.
5. **Notes** — manage persistent notes and generated artifacts.
6. **Lifecycle** — inspect memory confidence and lifecycle events.
7. **Consolidation** — review and apply memory consolidation.
8. **System Dashboard** — inspect memory and system metrics.

## Architecture

```mermaid
flowchart LR
    U[User] <--> FE[React + Vite frontend]
    FE <--> API[FastAPI backend]
    API <--> MEM[Memory services]
    API <--> AG[Agent execution engine]
    MEM <--> DB[(Neon PostgreSQL)]
    AG <--> DB
    MEM <--> EMB[Nebius embeddings]
    API <--> LLM[Nebius LLM]
    DB --- VEC[pgvector + full-text search]
```

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8 |
| Backend | Python, FastAPI |
| Database | Neon PostgreSQL, `asyncpg` |
| Vector search | PostgreSQL `pgvector`, 1024-dimensional embeddings |
| LLM and embeddings | Nebius TokenFactory; Nemotron model and Qwen embedding model |
| Agent orchestration | Python DAG planning, bounded execution, durable checkpoints |
| Deployment configuration | Vercel configuration and a Render Blueprint |

## Repository structure

```text
MEMORA-AI/
├── api/                 # Vercel ASGI entry point
├── backend/
│   ├── app/
│   │   ├── agent/       # Planner, orchestrator, policies, approvals, tools
│   │   └── services/    # Memory, retrieval, lifecycle, and dashboard services
│   ├── run_all_tests.py
│   └── test_*.py
├── frontend/
│   └── src/             # React application and workspace components
├── docs/                # Architecture, testing, deployment, environment guides
├── render.yaml
├── vercel.json
└── README.md
```

## Getting started

### Prerequisites

- Python 3.11 or newer compatible with the backend dependencies
- Node.js compatible with the Vite version in `frontend/package.json`
- A Neon PostgreSQL database with the `pgvector` extension enabled
- A Nebius TokenFactory API key

### 1. Configure the backend

From the repository root:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env` and provide at least:

```env
DATABASE_URL=your_neon_postgres_connection_string
NEBIUS_API_KEY=your_nebius_api_key
AUTH_SECRET_KEY=your_secure_random_secret
```

The supplied `backend/.env.example` documents the additional model, embedding, CORS, pool, and worker settings. Do not commit real credentials or populated `.env` files.

Start the API from the `backend/` directory:

```powershell
uvicorn app.main:app --reload --port 8000
```

The local API health endpoint is available at `http://localhost:8000/health`; interactive API documentation is at `http://localhost:8000/docs`.

### 2. Configure the frontend

Open a second terminal from the repository root:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

For local development, the frontend environment file uses:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Open the Vite URL printed in the terminal (typically `http://localhost:5173`).

## Testing

The repository includes a unified test runner and suites covering database/API behavior, memory retrieval and lifecycle, agent execution, security hardening, fault recovery, and serverless execution.

Run commands from the repository root:

```powershell
# Show registered suites
python backend/run_all_tests.py --list

# Run all registered suites
python backend/run_all_tests.py --all

# Skip suites that require live external LLM calls
python backend/run_all_tests.py --skip-live

# Run database-dependent suites
python backend/run_all_tests.py --category db

# Run one suite
python backend/run_all_tests.py --suite test_serverless_slices.py
```

Some suites require a configured Neon database; suites marked as live also make calls to the Nebius API. Review [docs/TESTING.md](docs/TESTING.md) before running tests against a shared database or using live credentials.

Check the frontend build and lint:

```powershell
cd frontend
npm run build
npm run lint
```

## Deployment

The repository contains deployment configuration for:
- **Vercel:** `vercel.json` and the Python ASGI entry point at `api/index.py`.
- **Render:** `render.yaml` Blueprint for a FastAPI backend and React/Vite static frontend.

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for the documented Vercel deployment workflow and environment configuration. The presence of deployment files does not by itself mean a deployment is currently active.

### Agent execution model

The serverless configuration uses bounded API execution slices and database-backed checkpoints rather than relying on a continuously running in-process worker. A task may need an active client or a configured scheduled caller to continue requesting execution slices. Review the deployment guide before relying on unattended task execution.

## Documentation

- [System architecture](docs/ARCHITECTURE.md)
- [Testing strategy and suite inventory](docs/TESTING.md)
- [Deployment guide](docs/DEPLOYMENT.md)
- [Environment variables](docs/ENVIRONMENT_VARIABLES.md)

## Current technical constraints

- The memory embedding column is configured for 1024 dimensions. Changing the embedding dimension requires a compatible database migration and re-embedding strategy.
- Live LLM and embedding operations depend on the availability and latency of the configured Nebius service.
- Serverless task progression depends on callers continuing to invoke bounded execution slices or on an appropriately configured scheduled trigger.

## License

Released under the [MIT License](LICENSE).
