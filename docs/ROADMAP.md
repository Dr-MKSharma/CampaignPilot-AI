# Roadmap & Milestones — CampaignPilot AI

Each milestone ends with working, demoable software — no milestone depends on unfinished work from a later one. Human-in-the-loop approval is assumed until M7 explicitly introduces optional autonomy.

## M0 — Project Foundation (this stage)
- Repo structure, architecture docs, tech stack decisions (this document set)
- Docker Compose skeleton (Postgres, Redis, backend, frontend)
- CI pipeline: lint + test on PR
- **Exit criteria**: `docker-compose up` boots empty frontend + backend + DB with health checks passing.

## M1 — Auth & Org Foundation
- User registration/login, JWT auth, organization model
- Base dashboard shell (empty states)
- **Exit criteria**: A user can register, log in, and see an empty dashboard scoped to their org.

## M2 — Campaign & Content Data Model
- `campaigns`, `content_pieces` tables + CRUD API
- Campaign creation form (brief, goal, target platforms) in UI
- **Exit criteria**: A user can create a campaign brief and see it persisted with `draft` status — no AI yet.

## M3 — Content Creation Agent (text + image)
- Gemini-based caption/hashtag generation per platform
- Imagen-based poster/creative generation
- Review/approve/reject UI for generated content
- **Exit criteria**: Submitting a brief produces real AI-generated captions + images awaiting human approval.

## M4 — Scheduling Agent + Calendar
- Scheduling Agent recommends post times
- Content calendar UI (FullCalendar) with drag-to-reschedule
- **Exit criteria**: Approved content can be scheduled and viewed on a calendar.

## M5 — Publishing Integration
- Social account OAuth connect flow (Meta, LinkedIn, WhatsApp)
- Publishing Agent + Celery beat scheduled execution
- **Exit criteria**: A scheduled post actually publishes to a connected Instagram/Facebook/LinkedIn/WhatsApp account at its scheduled time.

## M6 — Analytics Agent + Reporting Dashboard
- Metrics ingestion from platform insights APIs
- Analytics dashboard (impressions, engagement rate, trends)
- **Exit criteria**: Published post performance is visible in-app within a defined polling window.

## M7 — Optimization Agent + Orchestrator Refinement
- A/B content variants, hashtag optimization using historical analytics
- Full Orchestrator Agent coordinating all specialists end-to-end
- Optional autonomous mode (`AUTO_PUBLISH_ENABLED=true`) for demo purposes
- **Exit criteria**: A single brief can flow brief → content → schedule → publish → analytics → optimized next-round content with minimal manual intervention.

## M8 — Hardening, Testing, Capstone Submission Prep
- Full test suite (unit/integration/e2e/agent eval harness)
- Deployment to Cloud Run + demo environment seeded with sample data
- Documentation pass, demo video/script, Kaggle write-up
- **Exit criteria**: Reproducible deployed demo + passing test suite + submission materials complete.

## Explicit Non-Goals for MVP (M0–M8)
- Support for platforms beyond Instagram, Facebook, LinkedIn, WhatsApp Business
- Billing/subscription system
- Fine-tuned/custom models (Gemini + prompt engineering only)
- Native mobile app
