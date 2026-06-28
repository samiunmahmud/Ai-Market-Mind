# CLAUDE.md — AI Marketing Engine

> This file is read by Claude Code at the start of every session. It is the single source of truth for project context, conventions, and "how we work here." Keep it tight. Update it when decisions change.

---

## 1. What this project is

A multi-tenant SaaS that takes a business description and autonomously produces:
- a marketing strategy
- multi-channel content (blog, ads, social, email)
- an SEO/GEO-optimized content cluster
- a landing page funnel
- automation workflows (n8n)
- an analytics dashboard with AI-generated insights

Architecture: Python FastAPI + Next.js + PostgreSQL/pgvector + Redis + LangGraph agents + Anthropic Claude + Langfuse observability + n8n automation.

---

## 2. Hard rules (do not violate)

1. **No code without a plan.** For any change touching more than one file, enter Plan Mode first and get approval.
2. **No inline prompts.** All LLM prompts live in `packages/prompts/library.py` and are documented in `docs/PROMPTS_LIBRARY.md`. Reference by name (`PROMPT_STRATEGY_PERSONA`), never paste.
3. **Tenant isolation everywhere.** Every query that touches `rag_chunks`, `content_assets`, `strategies`, `funnels`, `leads`, `events` must filter by `tenant_id`. There is a `tests/test_tenant_isolation.py` — keep it green.
4. **Typed end-to-end.** Pydantic on Python side, TypeScript types generated from OpenAPI on the web side. No `Any`, no `any`.
5. **Migrations only via Alembic.** Never `ALTER TABLE` by hand.
6. **Secrets only via env.** Never commit a real key. `.env.example` always reflects the current required vars.
7. **Tests required for**: every API route (happy + 1 error path), every agent node (input/output contract), every prompt (Promptfoo eval).
8. **Observability required.** Every LLM call goes through `services/llm.py` which wraps Langfuse `@observe()`. No raw `anthropic.messages.create()` in routes or agents.
9. **One PR = one concern.** Don't bundle "add SEO agent + fix bug + upgrade pydantic" in one commit.
10. **The web app never calls Anthropic directly.** Frontend → FastAPI → LLM. Always.

---

## 3. Tech stack at a glance

| | |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2.x async, Alembic, Pydantic v2, Celery |
| Frontend | Next.js 15 App Router, TypeScript, Tailwind, shadcn/ui, Tanstack Query |
| LLM | Anthropic Claude — Sonnet (default), Haiku (cheap/fast), Opus (strategy synthesis) |
| Agents | LangGraph (stateful graphs) + LangChain (tools/loaders) |
| RAG | pgvector + voyage-3 embeddings + hybrid (BM25 + vector) retrieval |
| Auth | Clerk |
| Observability | Langfuse (self-hosted dev, cloud prod) |
| Automation | n8n (self-hosted dev, cloud prod) |
| Tests | pytest, pytest-asyncio, Playwright (e2e), Promptfoo (evals) |
| Lint/Format | ruff + black for Python, biome for TS |
| Package mgmt | `uv` for Python, `pnpm` for Node |

---

## 4. Repo map (memorize this; don't re-explore)

```
apps/api          FastAPI service
apps/web          Next.js app
apps/workers      Celery workers (long content jobs, insights cron)
packages/rag      Ingestion + retrieval (importable from api & workers)
packages/prompts  Versioned prompt templates
packages/tools    LangChain tools the agents call
infra/            docker, n8n exports, langfuse config
docs/             PRD, ARCHITECTURE, PROMPTS_LIBRARY, DECISIONS
tests/            unit / integration / evals
.claude/          slash commands, subagents
```

---

## 5. Coding conventions

**Python**:
- `from __future__ import annotations` in every module
- async by default for I/O (routes, DB, LLM)
- Use `pydantic.BaseModel` for all data crossing a boundary
- Public functions get docstrings (1-line summary minimum)
- Tests next to features when possible: `apps/api/src/agents/strategy_agent.py` ↔ `apps/api/src/agents/test_strategy_agent.py`

**TypeScript**:
- Server Components by default; `'use client'` only when needed
- Server Actions for mutations, Tanstack Query for fetches
- All API responses typed via `openapi-typescript` generation

**SQL**:
- `snake_case`
- UUIDs for primary keys (`gen_random_uuid()`)
- `created_at TIMESTAMPTZ DEFAULT NOW()` on every table
- Indexes named `<table>_<columns>_idx`

**Git**:
- Conventional Commits: `feat(strategy): add persona node`
- Branch: `phase-N-feature-name`
- Squash on merge

---

## 6. How agents are structured

Every agent is a **LangGraph StateGraph** in `apps/api/src/agents/<name>_agent.py` following this template:

```python
class AgentState(BaseModel):
    # all fields used across nodes
    ...

def node_x(state: AgentState) -> dict:
    # pure function, returns partial state update
    ...

def build_graph() -> CompiledGraph:
    g = StateGraph(AgentState)
    g.add_node("x", node_x)
    g.add_edge(START, "x")
    g.add_edge("x", END)
    return g.compile(checkpointer=memory_saver)
```

Conventions:
- Nodes are pure functions of state → state delta
- LLM calls go through `services/llm.call_claude(prompt_name, vars, model)`
- Tools (web search, SEO scoring) are LangChain `BaseTool` subclasses in `packages/tools/`
- Graphs use a memory saver for checkpointing → resumable jobs

---

## 7. How RAG works here

- **Ingest**: URL/PDF → `packages.rag.ingest.run(source, tenant_id, doc_type)` → chunks in `rag_chunks` with `tenant_id`
- **Retrieve**: `packages.rag.retriever.search(query, tenant_id, k=8, doc_types=["brand"])` → returns ranked chunks
- **Always pass tenant_id**. There is no global corpus.
- **Embedding model**: voyage-3 (1024 dim). Don't switch without a migration plan — the index dimension is fixed.

---

## 8. Model routing (saves cost)

| Use | Model |
|---|---|
| Intent classification, routing, simple extraction | claude-haiku |
| Content generation (blog, ads, social, email) | claude-sonnet |
| Strategy synthesis, insights diagnosis | claude-opus (only when justified) |
| Brand-voice critic / fact check | claude-sonnet |

Set in `services/llm.py` — never hardcode model names in agents.

**Always enable prompt caching** for system prompts and retrieved RAG context (`cache_control={"type": "ephemeral"}`).

---

## 9. Things Claude Code should NOT do without asking

- Delete or rename files
- Modify `alembic/versions/*` after they've been applied
- Add a new third-party dependency
- Modify `.env.example` (just propose changes)
- Bump major versions
- Touch `docker-compose.yml` or CI workflow
- Generate more than ~200 lines of code in one shot — break it up

---

## 10. The "first response" pattern

When I open a new session, your first reply should be:

> Read CLAUDE.md ✓
> Today I'll work on: <feature from BUILD_GUIDE.md>
> Plan: <3–6 bullets>
> Files I'll touch: <list>
> I'll stop after: <acceptance criterion>
> Entering Plan Mode.

Don't start coding until I say "approved."

---

## 11. Common commands

```bash
# Boot everything
docker compose up -d

# API dev
cd apps/api && uv run uvicorn src.main:app --reload --port 8000

# Web dev
cd apps/web && pnpm dev

# DB migration
cd apps/api && uv run alembic revision --autogenerate -m "msg"
cd apps/api && uv run alembic upgrade head

# Tests
cd apps/api && uv run pytest
cd apps/api && uv run pytest tests/evals -m evals   # promptfoo wrappers

# Ingest a brand corpus
uv run python -m packages.rag.ingest --url https://example.com --tenant <id> --type brand
```

---

## 12. Where to find things

- Active TODO list: `docs/BUILD_GUIDE.md` (current phase section)
- All prompts: `docs/PROMPTS_LIBRARY.md`
- Past decisions: `docs/DECISIONS.md`
- Architecture diagram: `docs/ARCHITECTURE.md`
- Last week's insights report: `docs/insights/latest.md`

---

## 13. Glossary (Bengali devs and examiners both — keep it explicit)

- **Persona**: structured representation of the target user (role, pains, outcomes)
- **Pillar article**: long-form article (1500+ words) covering a topic broadly; supporting articles link back to it
- **GEO**: Generative Engine Optimization — structuring content so AI assistants (Perplexity, ChatGPT, etc.) cite it
- **A/B variant**: a `content_asset` with `variant_of` set to another `content_asset`
- **Strategy run**: a `strategies` row + its `status` lifecycle
- **Insights report**: weekly markdown produced by `insights_agent`, stored in `insights_reports`

---

_Last updated: <date> — bump this when you change anything above._
