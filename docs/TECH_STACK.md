# Technology Stack — CampaignPilot AI

## Decision Principles
- Favor Google-native tooling where it doesn't compromise quality (Kaggle × Google capstone alignment).
- Every layer must be independently testable and swappable (clean architecture / SOLID).
- Prefer managed services over self-hosted infra for anything that isn't core differentiation.

## Frontend
| Concern | Choice | Rationale |
|---|---|---|
| Framework | Next.js 14+ (App Router, TypeScript) | SSR for dashboard, file-based routing, strong ecosystem |
| Styling | Tailwind CSS + shadcn/ui | Fast, consistent, accessible components |
| State | Zustand + TanStack Query | Local UI state vs. server cache kept separate |
| Auth client | NextAuth.js (Google, Email/Password) | Standard, extensible OAuth handling |
| Charts | Recharts | Analytics dashboard visualizations |
| Calendar/Scheduler UI | FullCalendar | Content calendar view |

## Backend
| Concern | Choice | Rationale |
|---|---|---|
| API framework | FastAPI (Python 3.12) | Async-first, typed, auto OpenAPI docs, pairs naturally with Python AI/agent ecosystem |
| ORM | SQLAlchemy 2.0 + Alembic | Mature async ORM + migrations |
| Validation | Pydantic v2 | Shared schema layer between API and services |
| Task queue | Celery + Redis | Scheduled publishing, async agent jobs |
| Auth | OAuth2 + JWT (access/refresh) | Stateless, scalable auth |
| Caching | Redis | Session cache, rate limiting, agent memory cache |

## AI Agent Layer
| Concern | Choice | Rationale |
|---|---|---|
| LLM provider | Google Gemini API (Gemini 2.x) via Vertex AI or AI Studio | Capstone alignment; strong multimodal (text+image) support |
| Agent framework | Google Agent Development Kit (ADK) as primary; LangGraph as fallback/interop layer | ADK is purpose-built for Gemini multi-agent systems; LangGraph kept as an abstraction option if we need portability to other model providers later |
| Image generation | Google Imagen (via Vertex AI) | Native integration with Gemini stack for poster/creative generation |
| Vector memory | pgvector (inside PostgreSQL) | Avoids extra infra; sufficient for campaign/content embeddings at this scale |
| Prompt management | Versioned prompt templates in `/prompts`, loaded via a prompt registry service | Keeps prompts reviewable and testable like code |

## Database & Storage
| Concern | Choice | Rationale |
|---|---|---|
| Primary DB | PostgreSQL 16 | Relational integrity for campaigns/users/schedules; pgvector support |
| Object storage | Google Cloud Storage (GCS) | Generated images/video assets |
| Cache/Queue broker | Redis | Celery broker + cache |

## External Platform Integrations
| Platform | API |
|---|---|
| Instagram / Facebook | Meta Graph API |
| LinkedIn | LinkedIn Marketing API |
| WhatsApp Business | WhatsApp Business Cloud API |

## DevOps / Deployment
| Concern | Choice | Rationale |
|---|---|---|
| Containerization | Docker + docker-compose (local) | Parity across environments |
| CI/CD | GitHub Actions | Native to repo host, free tier sufficient |
| Hosting | Google Cloud Run (frontend + backend), Cloud SQL (Postgres), Memorystore (Redis) | Serverless scaling, Google-native, capstone alignment |
| IaC | Terraform (optional, post-MVP) | Reproducible infra once cloud footprint stabilizes |
| Monitoring | Google Cloud Logging + Sentry | Error tracking + structured logs |

## Testing
| Layer | Tool |
|---|---|
| Backend unit/integration | Pytest + pytest-asyncio |
| Frontend unit | Vitest + React Testing Library |
| E2E | Playwright |
| Agent evaluation | Custom eval harness (golden prompt/response sets) in `/tests` |

## Why not [alternative]?
- **Node/Express backend instead of FastAPI**: rejected — Python has the stronger AI/agent ecosystem (Gemini SDK, ADK, LangGraph all Python-first), and we'd otherwise need a second language purely for agents.
- **MongoDB instead of Postgres**: rejected — campaign/scheduling/analytics data is inherently relational (foreign keys between users, campaigns, posts, platforms); a document store would just re-implement joins in application code.
- **Pinecone/Weaviate for vectors**: deferred — pgvector avoids a second managed service until embedding volume actually demands it.
