# AI MARKETING ENGINE — Complete Build Guide

> Capstone Project: Production-grade AI marketing system with RAG + LangChain + LangGraph + real AI agents, built with Claude Code.

---

## 0. North Star (read this first)

**What you are building**: A multi-agent SaaS platform where a user describes their business and the system autonomously produces a marketing strategy, generates content (blog/ads/social/email), runs SEO + GEO optimization, builds a landing page funnel, schedules automation, and shows an analytics dashboard with AI insights.

**What makes it "industry-level"** (defensible during your defense):
- Clean monorepo, typed APIs, migrations, tests, CI/CD, Docker
- Real agentic patterns: LangGraph state machine + tools, not "ChatGPT wrapper"
- RAG over your brand voice + competitor + industry corpus (pgvector)
- Observability (Langfuse) + evals (Promptfoo)
- Auth, multi-tenant data isolation, rate-limited API

**What you are NOT building**: Enterprise SSO, billing, mobile apps, real Google Ads API spend. Stub those with mocks and call them out as future work.

---

## 1. Tech Stack (locked — don't change mid-build)

| Layer | Choice | Why |
|---|---|---|
| Repo layout | Monorepo with `pnpm` workspaces + Python `uv` | Clean separation, fast |
| Backend | **Python 3.12 + FastAPI** | LangChain/LangGraph are Python-first |
| Frontend | **Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui** | Standard, fast UI |
| DB | **PostgreSQL 16 + pgvector** | Single store for relational + embeddings |
| Cache/Queue | **Redis** + **Celery** (or RQ) | Async content jobs |
| Agent framework | **LangGraph** (orchestration) + **LangChain** (LLM/tool primitives) | State machines + tool calling |
| LLM | **Anthropic Claude (Sonnet for content, Haiku for cheap classification, Opus for strategy)** | Quality + cost mix |
| Embeddings | **voyage-3** or `text-embedding-3-small` | Quality vs cost |
| Automation | **n8n** (self-hosted via Docker) | Free Zapier alternative, OSS |
| Observability | **Langfuse** (self-hosted Docker) | LLM traces, evals, prompt versioning |
| Auth | **Clerk** (free tier) or **Supabase Auth** | Skip rolling your own |
| Deploy | **Docker Compose** for dev; **Railway / Fly.io / Render** for demo | Cheap, fast |
| Testing | **pytest + Playwright** | Backend + e2e |
| Evals | **Promptfoo** | Prompt regression |
| CI/CD | **GitHub Actions** | Free |

> If you've never touched LangGraph: read [https://langchain-ai.github.io/langgraph/](https://langchain-ai.github.io/langgraph/) tutorial 1 + 2 before Day 4. ~90 minutes.

---

## 2. Repo Structure

```
ai-marketing-engine/
├── CLAUDE.md                          # ← Claude Code reads this every session
├── README.md
├── docker-compose.yml
├── .env.example
├── .github/workflows/ci.yml
├── .claude/
│   ├── settings.json                  # Permissions, hooks
│   ├── commands/                      # Slash commands
│   │   ├── plan.md
│   │   ├── implement.md
│   │   ├── test.md
│   │   ├── review.md
│   │   └── agent.md
│   └── agents/                        # Subagents (Claude Code feature)
│       ├── code-reviewer.md
│       ├── test-writer.md
│       └── prompt-engineer.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── PRD.md
│   ├── PROMPTS_LIBRARY.md             # ← Source of truth for all prompts
│   ├── EVALS.md
│   └── DECISIONS.md                   # ADR-style log
├── apps/
│   ├── api/                           # FastAPI
│   │   ├── pyproject.toml
│   │   ├── alembic/                   # Migrations
│   │   └── src/
│   │       ├── main.py
│   │       ├── routers/               # /strategy /content /seo /funnel /analytics
│   │       ├── models/                # SQLAlchemy
│   │       ├── schemas/               # Pydantic
│   │       ├── services/
│   │       └── agents/                # LangGraph graphs
│   │           ├── strategy_agent.py
│   │           ├── content_agent.py
│   │           ├── seo_agent.py
│   │           ├── funnel_agent.py
│   │           └── insights_agent.py
│   ├── web/                           # Next.js
│   │   ├── app/
│   │   │   ├── (marketing)/           # Public landing
│   │   │   ├── (app)/dashboard/
│   │   │   ├── (app)/strategy/
│   │   │   ├── (app)/content/
│   │   │   ├── (app)/funnel/
│   │   │   └── (app)/analytics/
│   │   └── components/
│   └── workers/                       # Celery/RQ async jobs
├── packages/
│   ├── rag/                           # Ingestion + retrieval pipeline
│   │   ├── ingest.py
│   │   ├── retriever.py
│   │   └── chunker.py
│   ├── prompts/                       # Versioned prompt templates (Python)
│   │   └── library.py
│   └── tools/                         # LangChain tools the agents call
│       ├── web_search.py
│       ├── seo_analyzer.py
│       └── publish.py
├── infra/
│   ├── postgres/init.sql              # pgvector extension
│   ├── n8n/                           # Workflow JSON exports
│   └── langfuse/
└── tests/
    ├── unit/
    ├── integration/
    └── evals/                         # Promptfoo configs
```

---

## 3. The Token-Efficiency Rules (memorize)

These rules will save you 50–70% of your Claude Code spend.

1. **Plan before code.** Use Claude Code's **Plan Mode** (`Shift+Tab` to toggle) for every non-trivial feature. Get the plan reviewed, *then* implement. A 5-min plan saves a 2-hour rewrite.
2. **Strong `CLAUDE.md`** = Claude doesn't re-discover your project every session. Update it whenever decisions change.
3. **Reference files by path**, never paste. Say `@apps/api/src/agents/strategy_agent.py` — Claude reads it.
4. **Use subagents** (`.claude/agents/*.md`) for isolated tasks (code review, test writing, prompt engineering). Subagents have their own context — main context stays clean.
5. **Slash commands** for repeated workflows (`/test`, `/review`, `/agent <name>`). One token to invoke a 500-token instruction.
6. **`/clear` between unrelated tasks.** Don't drag a debug session into a feature build.
7. **Small commits, frequent.** Each commit = one logical change. Easier to revert without re-prompting.
8. **Write tests first** for agent logic. Then Claude can run tests and self-correct without your supervision.
9. **One source of truth for prompts**: `docs/PROMPTS_LIBRARY.md` + `packages/prompts/library.py`. Never inline a prompt in a route.
10. **Cache aggressively**: prompt caching (Anthropic supports it natively), embedding cache, retrieval cache.
11. **Use Haiku for cheap classification** (intent, routing, simple extraction). Reserve Sonnet for generation, Opus for strategy.
12. **Don't let Claude Code "explore"** without a goal. Always end your request with the *deliverable* ("...and stop").

---

## 4. Phase-by-Phase Build Plan (28-day sprint)

> Each phase has: **Goal → Setup prompt → Acceptance criteria → Token tip**.
> Use Plan Mode for every phase. Commit at every ✅.

---

### PHASE 0 — Foundation (Day 1–2)

**Goal**: Working monorepo, dockerized services, healthcheck routes, `CLAUDE.md` finalized.

**Prerequisites**:
- Install: Claude Code, Docker Desktop, pnpm, uv, Python 3.12, Node 20+
- Get API keys: Anthropic, Voyage (or OpenAI for embeddings), Clerk
- Create empty GitHub repo

**Day 1 — Open Claude Code in empty folder. First message:**

```
I'm starting a capstone project: an AI Marketing Engine. Before any code, do these
in order and STOP after each for my approval:

1. Read @docs/PRD.md, @docs/ARCHITECTURE.md, @CLAUDE.md (I'll paste them next)
2. Propose the initial folder scaffold matching the spec
3. Propose docker-compose.yml with: postgres+pgvector, redis, langfuse, n8n
4. Propose .env.example with all required keys

Do NOT generate code yet. Output as a plan in Plan Mode.
```

Then paste the three files (from this guide + `CLAUDE.md` + `ARCHITECTURE.md` from `docs/`).
Approve plan → switch out of Plan Mode → say "implement step 1" → review → commit → repeat.

**Day 2** — Bring up services:
```
Implement: alembic init for apps/api, create initial migration enabling
pgvector extension and a `tenants` + `users` table. Add a /healthz route
that pings DB, Redis, and Anthropic. Write a pytest that hits /healthz.
Stop after tests pass.
```

**✅ Acceptance**:
- `docker compose up` brings up Postgres, Redis, Langfuse, n8n
- `pytest tests/` passes (1 health test)
- GitHub Actions CI green
- Langfuse dashboard reachable at `localhost:3001`

**Token tip**: Don't ask Claude Code to "set up everything." Break it into 4–5 PRs. Each PR is small enough to review.

---

### PHASE 1 — Strategy Agent (Day 3–5)

**Goal**: Deliverable 1 from your capstone. User inputs business → agent outputs target audience, value prop, channel strategy, messaging angles.

**Architecture**:
```
POST /api/strategy → enqueue Celery job → LangGraph(strategy_agent)
  ├─ node: market_analysis (web_search tool)
  ├─ node: persona_synthesis (LLM)
  ├─ node: value_prop (LLM)
  ├─ node: channel_strategy (LLM)
  └─ node: messaging_angles (LLM)
→ persist to DB → notify frontend via polling/SSE
```

**Prompt to Claude Code (in Plan Mode)**:
```
Design the strategy agent as a LangGraph StateGraph. Requirements:
- State: BusinessInput, MarketContext, Persona, ValueProp, Channels, Angles
- Tools: web_search (use Tavily or Serper for now)
- Output a Pydantic StrategyDocument
- Each node calls Anthropic with the prompt from packages/prompts/library.py
- Stream node updates via Langfuse

Show me the graph diagram (mermaid), state schema, and node signatures BEFORE
implementation. No code yet.
```

Approve plan → implement one node at a time → write a Promptfoo eval per node.

**✅ Acceptance**:
- `POST /api/strategy` with `{"business": "SaaS time-tracking for agencies"}` returns a full Strategy in <60s
- Langfuse shows the trace with all 5 nodes
- One eval per node passes
- UI page `/strategy` renders the output

**Token tip**: Build agent nodes in **isolation first** (write `node_persona_synthesis(state)` as a pure function with tests), then wire into the graph. Debugging a wired graph is 10x more tokens.

---

### PHASE 2 — RAG + Content Engine (Day 6–11)

**Goal**: Deliverable 2. User uploads brand docs (or pastes website URL) → system ingests → content agents produce blog, ads, social, email, all in brand voice.

**Architecture**:
```
Ingestion: URL/PDF → load → chunk (semantic) → embed (voyage-3) → pgvector
Retrieval: query → embed → ANN search → rerank (cohere optional) → top-k

Content Graph (LangGraph):
START → brief_parser → researcher (RAG + web) → outliner → writer
     → seo_optimizer → fact_checker → brand_voice_critic → REVISE-or-END
```

**Day 6–7**: Build the RAG pipeline as a standalone module (`packages/rag/`). Test on 5 sample docs before touching agents.

**Prompt**:
```
Build packages/rag/ with:
- ingest.py: accepts URL or PDF, extracts, semantic-chunks (max 800 tokens, 150 overlap)
- embeds via voyage-3, stores in pgvector with metadata (source, tenant_id, type)
- retriever.py: hybrid search (BM25 + vector) with reranking
- CLI: `python -m rag.ingest --url <url> --tenant <id>`

Write integration tests using a test corpus in tests/fixtures/sample_corpus/.
Stop when 5 docs ingest cleanly and a sample query returns relevant chunks.
```

**Day 8–11**: Content agents, one per channel:

```
Implement the content LangGraph. Each node uses the prompts from
docs/PROMPTS_LIBRARY.md sections 4.1–4.4. Brand-voice-critic loops up to 2x.

Routes:
POST /api/content/blog       → 1 article
POST /api/content/ads        → 15 variants (5 each: Google/Meta/LinkedIn)
POST /api/content/social     → 20 posts (mixed types)
POST /api/content/email      → 5-email sequence

All routes share the content graph but parameterize the channel_node.
Persist outputs to `content_assets` table with version + parent_strategy_id.
```

**✅ Acceptance**:
- Ingest a real brand site (e.g., linear.app), then generate 15 ads — they sound like Linear
- Brand-voice critic actually rejects off-brand drafts (write a test that proves it)
- All 4 channels working in UI

**Token tip**: Write a **single shared `generate(channel, brief, context)` function** with channel-specific prompt templates. Don't duplicate agent code per channel.

---

### PHASE 3 — SEO + GEO System (Day 12–14)

**Goal**: Deliverable 3. Keyword DB, topic clusters, optimized articles, GEO-friendly structure.

**Architecture**:
```
SEO Agent (LangGraph):
seed_keywords → expand (DataForSEO or free: Google Suggest scrape)
  → cluster (embeddings + KMeans)
  → score (volume*intent/difficulty - mock difficulty if no API)
  → pillar_picker → write_pillar → write_supporting (x3)
  → geo_optimizer (adds: Direct Answer, FAQs, Key Takeaways, semantic markup)
```

**Prompt**:
```
Build apps/api/src/agents/seo_agent.py. Use a free keyword source for the demo:
scrape Google autocomplete + People-Also-Ask. Add a `mock_seo_metrics` flag
that fills in plausible volume/difficulty so the pipeline runs without paid APIs.

GEO optimizer must produce JSON-LD FAQPage schema and a 3-sentence "Direct Answer"
block at the top of every article. Reference docs/PROMPTS_LIBRARY.md section 5.

Acceptance: input "AI marketing automation" → output: 50+ keywords, 4 clusters,
1 pillar + 3 supporting articles, all with GEO blocks.
```

**✅ Acceptance**:
- 50+ keywords with 4 clusters in DB
- Pillar article scores >70 on a basic SEO checklist
- Articles render with FAQ schema in HTML source
- Perplexity-style query test: ask Perplexity AI a target question, see if your article *would* be citable (manual judgment)

**Token tip**: Keep the SEO scoring rules in a YAML file, not in prompts. Prompts call a Python tool `score_article(html) -> SEOScore`. Deterministic = no token cost.

---

### PHASE 4 — Funnel + Landing Page (Day 15–17)

**Goal**: Deliverable 4. Generate landing page + ad variants + capture form, all consistent.

**Architecture**:
```
POST /api/funnel/generate
  → funnel_agent:
      headline_writer → hero_writer → benefits → social_proof
      → cta_optimizer → variant_generator (A/B/C)
  → returns: 3 landing page versions as JSON (block-based)
Frontend: /preview/[funnel_id] renders the JSON via shadcn components
Lead capture: POST /api/leads → triggers n8n webhook → email sequence
```

**Prompt**:
```
Design the funnel as block-based JSON (sections: hero, problem, solution,
benefits, social_proof, cta). The agent outputs the JSON; the Next.js page
renders it. This way A/B variants = different JSON, not different code.

Build:
1. Pydantic models for FunnelPage and its blocks
2. funnel_agent LangGraph
3. Next.js page that renders FunnelPage JSON
4. A simple A/B router (?variant=a|b|c)

Stop after one full funnel renders end-to-end.
```

**✅ Acceptance**:
- Generate funnel from strategy ID → 3 variants in DB
- Public preview URL works
- Form submit creates a lead row, fires n8n webhook
- Webhook triggers welcome email (use Resend or n8n's email node)

**Token tip**: Don't have the agent write HTML/CSS. JSON only. Rendering is deterministic frontend code.

---

### PHASE 5 — Automation Workflows (Day 18–20)

**Goal**: Deliverable 5. n8n workflows for content publishing, lead handling, scheduled social.

**Three workflows (export as JSON, commit to `infra/n8n/`)**:

1. **Content Publishing**: Trigger (webhook from API) → branch by channel → publish to Ghost/WordPress (blog) / Buffer (social) / Mailgun (email) / Slack (notify team)
2. **Lead Nurture**: New lead webhook → CRM upsert (HubSpot or Airtable) → enroll in email sequence → tag based on source
3. **Daily Social Scheduler**: Cron → fetch unscheduled posts → schedule via Buffer API → log to DB

**Prompt** (for the API integration side):
```
Add to apps/api:
- POST /webhooks/n8n/* endpoints with HMAC verification
- Outbound webhook trigger from content_agent on completion
- A `publication_status` field on content_assets (draft/scheduled/published)

In infra/n8n/ create README explaining how to import the 3 JSON workflows
and configure credentials. Don't include real API keys.
```

**✅ Acceptance**:
- Generated blog post → click "Publish" → appears on a (test) Ghost site within 30s
- New lead → appears in Airtable within 10s → first email sent within 1 min
- 5 scheduled posts → 1 publishes each day automatically (demo with 5-min intervals)

**Token tip**: n8n is a *visual* tool. Build workflows in the UI, then export JSON to commit. Don't try to have Claude Code write n8n JSON from scratch — error-prone.

---

### PHASE 6 — Analytics + Optimization Loop (Day 21–24)

**Goal**: Deliverable 6. KPI dashboard + AI Insights agent + weekly optimization workflow.

**Architecture**:
```
Events: PostHog (free tier) or self-hosted Plausible for traffic/conversion
        + your own `events` table for in-app actions

Dashboard: Next.js page using Recharts, queries your /api/analytics endpoints

Insights Agent (LangGraph):
  fetch_metrics → detect_anomalies (statistical) → diagnose (LLM + RAG over historical)
    → recommend_actions → rank_by_impact → write_report
  Runs weekly via Celery beat → posts to Slack
```

**Prompt**:
```
Build /api/analytics with endpoints:
  GET /overview        → traffic, conversions, CAC, CTR, top content
  GET /content/:id     → impressions, CTR, time on page, conversions
  GET /experiments     → A/B test results with statistical significance

Then build insights_agent that runs weekly:
- Pulls last 7 days metrics
- Compares to prior 7 days + 28-day baseline
- For each anomaly (>2σ), calls LLM to diagnose with context from RAG
- Outputs a markdown report posted to #marketing-insights in Slack

Add a "Run insights now" button on dashboard for demos.
```

**✅ Acceptance**:
- Dashboard shows 6+ KPIs with charts
- Insights report identifies at least 1 real anomaly in test data
- Each insight has: what changed, hypothesis, recommended action, confidence
- Posted to Slack via webhook

**Token tip**: The insights agent is where evals matter most. Build a fixture of historical scenarios with "ground truth" recommendations and run Promptfoo against every prompt change.

---

### PHASE 7 — Integration, Polish, Deploy (Day 25–28)

**Day 25 — End-to-end demo flow**:
```
Implement a "Demo Mode" button on the homepage that:
1. Creates a tenant with sample brand "TimeTracker AI"
2. Runs strategy → content → seo → funnel → schedules automation
3. Shows progress with SSE
4. Lands user on dashboard with all assets generated and 7 days of fake metrics

Total runtime target: <5 minutes for a viewer to see everything.
```

**Day 26 — Documentation**:
- `README.md` with architecture diagram, setup, demo gif
- `docs/ARCHITECTURE.md` finalized
- `docs/DECISIONS.md` — ADR for every major choice
- API docs auto-generated from FastAPI (OpenAPI → Scalar)

**Day 27 — Deploy**:
- Railway: API + workers
- Vercel: web app
- Supabase (managed): Postgres + pgvector (saves you ops)
- Upstash: Redis
- Langfuse Cloud (free tier) instead of self-host
- n8n Cloud (free tier) instead of self-host

**Day 28 — Defense prep**:
- Loom video walkthrough (10 min)
- Slide deck (12 slides max): Problem → Solution → Architecture → Demo → Tech Deep Dive (agents, RAG, LangGraph) → Evals & Observability → What's Next
- Print: ARCHITECTURE.md, one trace from Langfuse, one eval report

---

## 5. The Daily Claude Code Workflow

```
Morning:
  cd ai-marketing-engine
  claude  (Pro plan)
  > /clear
  > Read CLAUDE.md and today's section of BUILD_GUIDE.md.
    State what you'll work on today and what you'll skip. Then enter Plan Mode.

Mid-task:
  - Use subagents for code review (no context bloat)
  - Commit every ~30 min
  - When you feel context getting big: /compact with a summary instruction

End of day:
  > Update DECISIONS.md with any choices made today.
  > Update CLAUDE.md if any project rules changed.
  > git push
```

---

## 6. Database Schema (initial)

```sql
-- 001_initial.sql (alembic generates this for real)

CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  clerk_id TEXT UNIQUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE strategies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  business_input JSONB NOT NULL,
  persona JSONB,
  value_prop JSONB,
  channels JSONB,
  angles JSONB,
  status TEXT DEFAULT 'pending',  -- pending/running/done/failed
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE rag_documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  source TEXT NOT NULL,         -- url or filename
  doc_type TEXT,                -- brand|competitor|industry
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE rag_chunks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID REFERENCES rag_documents(id) ON DELETE CASCADE,
  tenant_id UUID REFERENCES tenants(id),
  content TEXT NOT NULL,
  embedding vector(1024),       -- voyage-3 dim
  metadata JSONB,
  CONSTRAINT chunks_tenant_idx UNIQUE (tenant_id, id)
);
CREATE INDEX ON rag_chunks USING hnsw (embedding vector_cosine_ops);

CREATE TABLE content_assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  strategy_id UUID REFERENCES strategies(id),
  channel TEXT NOT NULL,         -- blog|google_ad|meta_ad|linkedin_ad|social|email
  variant_of UUID REFERENCES content_assets(id),  -- for A/B
  body JSONB NOT NULL,           -- structured content
  status TEXT DEFAULT 'draft',
  published_url TEXT,
  metrics JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE keywords (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  term TEXT NOT NULL,
  type TEXT,                     -- primary|secondary|long_tail|question
  cluster_id UUID,
  volume INT,
  difficulty INT,
  intent TEXT
);

CREATE TABLE funnels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  strategy_id UUID REFERENCES strategies(id),
  blocks JSONB NOT NULL,         -- ordered block array
  variant_label TEXT DEFAULT 'A',
  is_live BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  funnel_id UUID REFERENCES funnels(id),
  email TEXT NOT NULL,
  data JSONB,
  source TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE events (
  id BIGSERIAL PRIMARY KEY,
  tenant_id UUID,
  event_type TEXT,
  entity_id UUID,
  properties JSONB,
  occurred_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE insights_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  period_start DATE,
  period_end DATE,
  report_md TEXT,
  actions JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 7. Environment Variables (`.env.example`)

```bash
# --- Anthropic (the app's API budget — separate from your Claude Pro) ---
ANTHROPIC_API_KEY=

# --- Embeddings ---
VOYAGE_API_KEY=
# or OPENAI_API_KEY for fallback

# --- Database ---
DATABASE_URL=postgresql+psycopg://app:app@localhost:5432/marketing
REDIS_URL=redis://localhost:6379/0

# --- Auth ---
CLERK_SECRET_KEY=
CLERK_PUBLISHABLE_KEY=

# --- Observability ---
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_HOST=http://localhost:3001

# --- Optional / paid (gated behind feature flag) ---
TAVILY_API_KEY=                # web search
SERPER_API_KEY=
DATAFORSEO_LOGIN=
DATAFORSEO_PASSWORD=
COHERE_API_KEY=                # reranking

# --- Publishing ---
RESEND_API_KEY=
GHOST_ADMIN_API_KEY=
BUFFER_ACCESS_TOKEN=

# --- n8n ---
N8N_WEBHOOK_BASE=http://localhost:5678
N8N_HMAC_SECRET=

# --- Misc ---
TENANT_DEMO_ID=demo-tenant
LOG_LEVEL=INFO
```

---

## 8. Evals Strategy (the "industry-level" differentiator)

Most capstones skip this. Yours won't.

**For each agent**, build a Promptfoo eval suite in `tests/evals/`:

```yaml
# tests/evals/strategy_persona.yaml
providers:
  - id: anthropic:messages:claude-sonnet-4-5
tests:
  - vars:
      business: "B2B SaaS time-tracking for marketing agencies"
    assert:
      - type: contains-any
        value: ["agency owner", "operations manager", "account director"]
      - type: llm-rubric
        value: "Persona has 3+ concrete pain points and 2+ desired outcomes"
      - type: javascript
        value: "output.painPoints.length >= 3 && output.painPoints.length <= 5"
```

Run on every PR via GitHub Actions. **This alone moves your project from student-grade to industry-grade.**

---

## 9. Observability (Langfuse setup)

Every LLM call is traced. Add to `apps/api/src/services/llm.py`:

```python
from langfuse.decorators import observe, langfuse_context

@observe()
def call_claude(messages, prompt_name: str, model="claude-sonnet-4-5"):
    langfuse_context.update_current_observation(
        name=prompt_name,
        metadata={"model": model}
    )
    # ... actual call
```

In Langfuse you'll see:
- Full trace per request (5 nodes of strategy agent visible)
- Token + cost per node
- Latency per node
- Manual scoring on output quality

In your defense, demoing Langfuse > any slide.

---

## 10. What to Cut if Time Runs Short

Priority order (keep top, cut bottom):
1. Strategy agent ✅ — must have
2. Content engine (blog + ads + email) ✅ — must have
3. RAG over brand voice ✅ — must have
4. SEO agent (keywords + 1 article) ✅ — must have
5. Funnel page (single variant) ✅ — must have
6. Insights agent (with mock data) ✅ — must have
7. n8n automation — nice to have, can demo as JSON
8. Social agent + scheduler — cut to "future work"
9. A/B testing math — cut to "future work"
10. Multi-tenancy beyond single demo tenant — cut

---

## 11. Defense Talking Points (memorize these)

When examiner asks:

**Q: Why LangGraph over plain function chains?**
A: State persistence across nodes, built-in retries, conditional branching (the brand-voice critic loops back), and streaming intermediate state to the frontend. Plus Langfuse integration is native.

**Q: How is this different from a ChatGPT wrapper?**
A: Three things: (1) Persistent RAG over tenant-specific brand corpus, so output respects voice not just topic. (2) Multi-step agentic loops with tool use and self-critique, not single prompts. (3) Evaluation harness — every prompt has regression tests.

**Q: What happens at scale?**
A: Async via Celery, Redis-backed; embeddings batched; pgvector HNSW index for sub-100ms retrieval at 1M chunks. Bottleneck is LLM rate limits — solved with prompt caching (Anthropic native) and Haiku for cheap nodes.

**Q: What's your evaluation methodology?**
A: Three layers: (1) unit tests on deterministic logic, (2) Promptfoo evals on every prompt with golden datasets, (3) Langfuse manual scoring in production for drift detection.

**Q: Cost per generation?**
A: With Haiku for routing + Sonnet for generation + prompt caching, a full content pack (1 blog + 15 ads + 20 social + 5 emails) runs ~$0.40 in Anthropic costs. Show them the Langfuse cost dashboard.

---

## 12. References (just enough — don't get lost in them)

Read in this order, only what you need:

1. **LangGraph quickstart**: https://langchain-ai.github.io/langgraph/tutorials/introduction/ (90 min)
2. **Anthropic prompt caching**: https://docs.claude.com/en/docs/build-with-claude/prompt-caching (30 min)
3. **pgvector + HNSW**: https://github.com/pgvector/pgvector#hnsw (20 min)
4. **Langfuse + LangGraph**: https://langfuse.com/docs/integrations/langchain/example-python-langgraph (30 min)
5. **n8n self-hosting**: https://docs.n8n.io/hosting/installation/docker/ (20 min)

GitHub repos you cited — skim, don't clone-and-modify. Your architecture should be your own; their patterns can inspire, not template.

---

## 13. Final Sanity Checklist Before Submission

- [ ] `docker compose up` works on a clean machine
- [ ] Demo Mode runs full pipeline in <5 min
- [ ] All 6 deliverables visible in UI
- [ ] At least 1 Langfuse trace per agent saved as screenshot
- [ ] Eval suite green in CI
- [ ] Architecture diagram in README
- [ ] Loom video (10 min) walks through code + demo
- [ ] DECISIONS.md has 10+ ADRs
- [ ] PRD.md is updated to match what was built (not what was planned)
- [ ] One real-world use case demo'd live (e.g., generate marketing for your actual college club)

---

**You've got this. Open Claude Code in your empty folder and start with the Day 1 prompt above. One phase at a time. Commit often.**
