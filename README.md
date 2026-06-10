# 🚨 SwiggyOps — AI Operational Reliability Copilot

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF6B35?style=flat)
![Claude](https://img.shields.io/badge/Claude-Anthropic-8B5CF6?style=flat)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Streams-DC382D?style=flat&logo=redis&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Tracing-425CC7?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow?style=flat)

> **What if one AI system could detect, diagnose, and fix food delivery failures before a human even notices?**

SwiggyOps is a production-grade, multi-agent AI system that autonomously monitors, diagnoses, and resolves operational failures in food delivery workflows — built on [Swiggy's MCP APIs](https://mcp.swiggy.com/builders/). It combines LangGraph agent orchestration, Claude-powered root cause analysis, RAG on historical incident data, and a React ops dashboard with Human-in-the-Loop (HITL) approval flows.

---

## 🎯 The Problem

Food delivery platforms handle millions of orders daily. When things go wrong — a stuck order, an offline restaurant, a payment loop — the mean time to resolution (MTTR) depends on a human noticing, diagnosing, and acting. That takes time. SwiggyOps eliminates that gap with autonomous AI agents.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  React / TypeScript Dashboard                │
│         (Live Incident Feed · Agent Traces · HITL)          │
└─────────────────────────┬───────────────────────────────────┘
                          │ REST / WebSocket
┌─────────────────────────▼───────────────────────────────────┐
│                 FastAPI Orchestration Layer                   │
│              (Python · JWT Auth · REST API)                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│              LangGraph Multi-Agent System                     │
│                                                              │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │   Monitor   │  │  Diagnosis   │  │    Resolver      │   │
│  │   Agent     │→ │   Agent      │→ │    Agent         │   │
│  │             │  │  (Claude)    │  │  (Swiggy MCP)    │   │
│  └─────────────┘  └──────────────┘  └──────────────────┘   │
│         ↓                ↓                   ↓               │
│  ┌─────────────┐  ┌──────────────┐                          │
│  │   Notify    │  │  Postmortem  │                          │
│  │   Agent     │  │   Agent      │                          │
│  │             │  │   (RAG)      │                          │
│  └─────────────┘  └──────────────┘                          │
└─────────────────────────┬───────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼──────┐  ┌───────▼──────┐  ┌──────▼───────┐
│  PostgreSQL  │  │    Redis     │  │ OpenTelemetry │
│  + pgvector  │  │   Streams    │  │  + Jaeger     │
│  (RAG Store) │  │  (Async Q)   │  │ (Tracing)     │
└──────────────┘  └──────────────┘  └──────────────┘
                          │
              ┌───────────▼──────────┐
              │     Swiggy MCP       │
              │  Food · Instamart    │
              └──────────────────────┘
```

---

## 🤖 Agent Breakdown

### 🔍 Monitor Agent
Polls Swiggy MCP APIs on a configurable schedule (default: every 30s) and detects operational anomalies — stuck orders, offline restaurants, payment loops, delivery delays. Publishes anomaly events to Redis Streams for async processing.

### 🧠 Diagnosis Agent *(Claude-powered)*
Consumes anomaly events and uses Claude (Anthropic API) to reason about root cause. Queries the RAG pipeline (pgvector on PostgreSQL) to surface similar past incidents and their resolutions. Produces a structured diagnosis with confidence score and recommended action.

### 🔧 Resolver Agent
Attempts autonomous resolution via Swiggy MCP API calls — reassigning orders, flagging restaurants, retrying payments. If the issue cannot be resolved autonomously, escalates to the HITL approval queue with full diagnosis context.

### 📣 Notify Agent
Sends real-time alerts to the ops dashboard via WebSocket. Includes full agent reasoning trace so operators understand exactly what the AI did and why.

### 🧾 Postmortem Agent *(RAG-powered)*
After every resolved incident, auto-generates a structured postmortem report — timeline, root cause, resolution steps, and pattern analysis from historical incidents. Stores embeddings back into pgvector for future RAG queries.

---

## 🛠️ Tech Stack

| Layer | Cloud Deployment | Local / Self-Hosted |
|---|---|---|
| **Backend** | FastAPI (Python) | FastAPI (Python) |
| **Agent Orchestration** | LangGraph | LangGraph |
| **LLM** | Claude (Anthropic API) | Claude (Anthropic API) |
| **Vector Store** | PostgreSQL + pgvector | ChromaDB |
| **Message Queue** | AWS SQS | Redis Streams |
| **Event Triggers** | AWS Lambda | APScheduler |
| **Observability** | AWS CloudWatch | OpenTelemetry + Jaeger |
| **Deployment** | AWS Elastic Beanstalk | Railway / Render |
| **Frontend** | Vercel (React/TypeScript) | Vercel (React/TypeScript) |
| **Database** | Neon (Serverless Postgres) | Local PostgreSQL |

---

## 📁 Project Structure

```
swiggyops/
├── agents/
│   ├── monitor_agent.py        # Anomaly detection & polling
│   ├── diagnosis_agent.py      # Claude-powered root cause analysis
│   ├── resolver_agent.py       # Auto-resolution via Swiggy MCP
│   ├── notify_agent.py         # Real-time alert dispatch
│   └── postmortem_agent.py     # Incident report generation (RAG)
├── graph/
│   └── swiggyops_graph.py      # LangGraph agent orchestration graph
├── api/
│   ├── main.py                 # FastAPI entrypoint
│   ├── routes/
│   │   ├── incidents.py        # Incident CRUD endpoints
│   │   ├── hitl.py             # Human-in-the-Loop approval endpoints
│   │   └── ws.py               # WebSocket for live dashboard
│   └── middleware/
│       └── auth.py             # JWT authentication
├── rag/
│   ├── embeddings.py           # Claude embedding generation
│   ├── vector_store.py         # pgvector / ChromaDB abstraction
│   └── retriever.py            # Incident history retrieval
├── mcp/
│   └── swiggy_client.py        # Swiggy MCP API client
├── queue/
│   ├── redis_streams.py        # Redis Streams (local)
│   └── sqs_client.py           # AWS SQS (cloud)
├── observability/
│   └── telemetry.py            # OpenTelemetry instrumentation
├── dashboard/                  # React/TypeScript frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── IncidentFeed.tsx
│   │   │   ├── AgentTrace.tsx
│   │   │   └── HITLApproval.tsx
│   │   └── App.tsx
│   └── package.json
├── tests/
│   ├── test_agents.py
│   └── test_api.py
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL with pgvector extension (or Docker)
- Redis (or Docker)
- Anthropic API key
- Swiggy MCP API credentials

### 1. Clone the repo
```bash
git clone https://github.com/JeffAckerman/swiggyops.git
cd swiggyops
```

### 2. Set up environment
```bash
cp .env.example .env
# Fill in your API keys and credentials
```

```env
ANTHROPIC_API_KEY=your_anthropic_api_key
SWIGGY_MCP_CLIENT_ID=your_swiggy_client_id
SWIGGY_MCP_CLIENT_SECRET=your_swiggy_client_secret
DATABASE_URL=postgresql://localhost:5432/swiggyops
REDIS_URL=redis://localhost:6379
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
cd dashboard && npm install
```

### 4. Start infrastructure
```bash
docker-compose up -d  # PostgreSQL + pgvector + Redis + Jaeger
```

### 5. Run the app
```bash
# Backend
uvicorn api.main:app --reload

# Frontend
cd dashboard && npm run dev
```

---

## 🔭 Observability

Every agent hop is instrumented with OpenTelemetry. View full distributed traces in Jaeger at `http://localhost:16686` — see exactly which agent fired, what Claude reasoned, and how long each step took.

---

## 🔐 Security

- JWT-based authentication on all API endpoints
- Swiggy MCP credentials stored in environment variables only
- HITL approval required for all auto-resolution actions affecting live orders
- No user transaction data stored beyond session scope

---

## 🗺️ Roadmap

- [x] Project architecture & repository setup
- [ ] Monitor Agent — Swiggy MCP polling & anomaly detection
- [ ] Diagnosis Agent — Claude integration & RAG pipeline
- [ ] Resolver Agent — Auto-resolution via MCP APIs
- [ ] Notify Agent — WebSocket real-time alerts
- [ ] Postmortem Agent — Incident report generation
- [ ] React Dashboard — Live ops UI with HITL flows
- [ ] OpenTelemetry instrumentation across all agents
- [ ] Docker Compose for full local stack
- [ ] AWS deployment guide

---

## 🤝 Built With

- [LangGraph](https://github.com/langchain-ai/langgraph) — Multi-agent orchestration
- [Claude API](https://www.anthropic.com) — LLM reasoning backbone
- [Swiggy MCP](https://mcp.swiggy.com/builders/) — Food delivery APIs
- [FastAPI](https://fastapi.tiangolo.com) — Backend framework
- [pgvector](https://github.com/pgvector/pgvector) — Vector similarity search
- [OpenTelemetry](https://opentelemetry.io) — Distributed tracing

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Jeffrey William**
- GitHub: [@JeffAckerman](https://github.com/JeffAckerman)
- Email: jeffrey.william.dev@gmail.com

---

> *Built as part of the [Swiggy Builders Club](https://mcp.swiggy.com/builders/) program.*
