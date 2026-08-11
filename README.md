# Oleksandr Bilous

**AI Solutions Architect · Production LLM & Multi-Agent Systems**

I design and ship AI systems that run real work inside companies — multi-agent
architectures, enterprise RAG platforms, durable orchestration — and I stay on them
after go-live. 10+ B2B clients delivered across fintech, IT, retail and services.

Operator before engineer: I came into software from category management across a
national retail network, so I scope automation against measurable hours saved and
can defend the business case to a CFO and the architecture to a CTO in the same meeting.

---

| | |
|---|---|
| **1,300+** | staff on a company-wide RAG knowledge platform I built |
| **200+** | monthly active users on that platform |
| **−70%** | support workload after AI-routed support agents |
| **+100%** | client revenue in month 1 after automated lead qualification |
| **8** | agents in a self-hosted orchestration cluster on bare-metal hardware |

---

## What I build

- **Agentic systems in production** — LangGraph multi-agent workflows on async
  Python / FastAPI / PostgreSQL, Temporal for durable orchestration, checkpointing
  and fault recovery, LiteLLM model routing, explicit human-in-the-loop escalation.
- **Enterprise RAG** — Qdrant and pgvector retrieval, AST chunking, role-based
  access design, integration with existing CRMs and databases.
- **Private & on-premise AI** — for clients whose compliance policy blocks public
  LLM APIs: fine-tuned models deployed on client-owned servers against their own
  databases. Zero external egress.
- **Evaluation & observability as a deliverable** — Ragas evals, Traceloop tracing,
  cost / latency / quality monitoring, so silent failure modes surface before
  customers find them.
- **The boring parts that actually matter** — idempotency, retries, JSON-schema
  validation, explicit recovery paths. Nothing is set-and-forget.

## Stack

**Languages & backend** — Python (async), FastAPI, PostgreSQL, REST APIs, webhooks
**AI & agents** — LangGraph, LangChain, MCP, OpenAI / Anthropic / Gemini APIs, LiteLLM, prompt engineering, fine-tuning
**RAG & data** — Qdrant, pgvector, embeddings, semantic search
**Orchestration & ops** — Temporal, Docker, Linux, AWS, GCP, Prometheus, Grafana, CI/CD
**Automation** — n8n, Make.com, Playwright

## Selected work

**OpenClaw** *(private)* — 8-agent self-hosted LLM orchestration system on a
bare-metal Raspberry Pi 5. A central PM router delegates tasks, drives an explicit
state machine, validates worker outputs and escalates to a human — preventing both
execution loops and silent failures. ~15 production tasks running continuously at
zero cloud cost. Planning to open-source.

**Enterprise RAG platform** *(client work)* — shared knowledge core plus
per-department sections with role-based access for a 1,300-employee fintech.
Integrated with two CRMs and PostgreSQL, with automated API-spend monitoring on top.

**AI content pipelines** — autonomous pipelines running unattended in production:
bilingual AI news channels that ingest, deduplicate, summarise and publish on a
schedule, and a content factory that produced 50,000 TikTok subscribers in 2 months.

**Infrastructure background** — ran production node infrastructure for multiple
L1/L2 networks across up to 30 rented Linux servers: validators, RPC nodes,
monitoring, alerting, security hardening, automatic recovery.

> Most of what I build ships to client production, not to GitHub. Public repos here
> are demos and tooling; the substance is in the outcomes above.

## Currently

Senior Python Developer at **Workeron.ai**, building modular per-client agent
engines and one-click deployment orchestration.

Also taught automation and AI integration to **100+ students** and run in-house
AI-adoption training for client teams — enablement is part of how I hand a system
over, not an add-on.

## Contact

📧 sasha220709@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/oleksandr-bilous-automation/) 

Open to Senior AI Solutions Architect, AI Architect and Lead AI Engineer roles — remote.
