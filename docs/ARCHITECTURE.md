# Architecture — CampaignPilot AI

## 1. Guiding Style
Clean Architecture with strict dependency direction: **domain → services → infrastructure/api**. Nothing in `domain/` may import from `infrastructure/` or `api/`. Agents are treated as a first-class layer that *consumes* the same service layer the REST API uses — agents never talk to the database directly.

```
                    ┌────────────────────────┐
                    │        Frontend         │
                    │   Next.js Dashboard UI  │
                    └───────────┬─────────────┘
                                │ REST (OpenAPI)
                    ┌───────────▼─────────────┐
                    │        API Layer         │
                    │  FastAPI routers/api/    │
                    └───────────┬─────────────┘
                                │
                    ┌───────────▼─────────────┐
                    │      Service Layer       │◄──────────┐
                    │ backend/app/services/    │            │
                    │ (business logic, use     │            │
                    │  cases, orchestration)   │            │
                    └───────────┬─────────────┘            │
                                │                            │
              ┌─────────────────┼─────────────────┐          │
   ┌──────────▼─────────┐ ┌─────▼──────┐ ┌─────────▼───────┐│
   │  Domain Layer       │ │Infra Layer │ │  Agents Layer    ││
   │  entities, schemas, │ │ Postgres,  │ │ /agents          ││
   │  pure business rules│ │ Redis, GCS,│ │ Orchestrator +   ││
   │                      │ │ platform   │ │ specialist agents│
   │                      │ │ API clients│ │ call service     │
   └──────────────────────┘ └────────────┘ │ layer, never DB ─┘
                                             └───────────────────┘
```

## 2. Multi-Agent System Design
CampaignPilot AI is not one prompt — it is a coordinated set of specialist agents behind an **Orchestrator Agent**.

| Agent | Responsibility | Key Tools |
|---|---|---|
| **Orchestrator Agent** | Receives a campaign brief, decomposes it into tasks, delegates to specialists, merges results, handles retries/escalation | Task router, agent registry |
| **Content Creation Agent** | Generates captions, hashtags, ad copy, and images per platform tone/spec | Gemini text gen, Imagen, brand-voice prompt templates |
| **Optimization Agent** | A/B variant generation, hashtag/keyword optimization, tone tuning per platform | Historical performance data, Gemini |
| **Scheduling Agent** | Determines optimal post times per platform/audience, manages the content calendar | Analytics history, calendar service |
| **Publishing Agent** | Executes the actual post/publish calls against each platform API, handles platform-specific formatting & retries | Meta Graph API, LinkedIn API, WhatsApp Business API |
| **Analytics Agent** | Pulls post-performance metrics, summarizes trends, feeds learnings back to Optimization Agent | Platform insights APIs, DB aggregation |

Agents communicate through a shared **campaign context object** (structured, versioned) rather than free-text handoffs, so every step is auditable and testable independently of the LLM's non-determinism.

## 3. Request Lifecycle (example: "Create and schedule a campaign")
1. User submits a campaign brief via the frontend.
2. API layer validates input (Pydantic) and creates a `Campaign` record (status: `draft`).
3. Service layer invokes the **Orchestrator Agent** asynchronously (Celery task), returns `202 Accepted` with a job ID immediately.
4. Orchestrator calls Content Agent → generates draft content per platform → persisted as `ContentPiece` rows (status: `pending_review`).
5. User reviews/approves in the dashboard (human-in-the-loop checkpoint — required for MVP; full autonomy is a post-MVP toggle).
6. Scheduling Agent proposes send times → `ScheduledPost` rows created.
7. At scheduled time, Celery beat triggers Publishing Agent → calls the relevant platform API → updates `Post.status`.
8. Analytics Agent polls platform insights on a schedule → writes `AnalyticsMetric` rows → surfaces in dashboard and feeds Optimization Agent for the next cycle.

## 4. Cross-Cutting Concerns
- **Human-in-the-loop gate**: MVP requires explicit approval before publish; this is a config flag (`AUTO_PUBLISH_ENABLED`) so full autonomy can be demoed later without changing architecture.
- **Auditability**: every agent action is logged to an `AgentRun` table (input, output, model, tokens, latency) — required both for debugging and for the capstone's evaluation/observability story.
- **Idempotency**: publishing calls are keyed by `ScheduledPost.id` to prevent duplicate posts on retry.
- **Multi-tenancy**: all core tables are scoped by `organization_id` from day one, even though MVP may only serve one organization — retrofitting tenancy later is expensive.

## 5. Why Clean Architecture Here Specifically
Agents are inherently non-deterministic and will change models/providers over the project's life (Gemini model versions, possibly other providers later). Isolating them behind a service-layer interface means:
- The API and frontend never know whether a "content generation" call was served by an agent, a cached result, or a human override.
- Agent logic can be unit-tested with mocked LLM responses without spinning up the API.
- Swapping Gemini→another model, or ADK→LangGraph, touches only the `agents/` layer.
