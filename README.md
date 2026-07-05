# CampaignPilot AI

**"Create, Optimize, Schedule and Analyze Social Media Campaigns Automatically using AI Agents."**

An autonomous AI marketing platform that creates, optimizes, schedules, publishes, and analyzes admission campaigns across Instagram, Facebook, LinkedIn, and WhatsApp Business — a full AI marketing department, not a single poster generator.

Built as a capstone project for the Google × Kaggle AI Agents program.

## Status
🏗️ Milestone M0 — architecture and project foundation. No application code yet (see [docs/ROADMAP.md](docs/ROADMAP.md)).

## Documentation
- [Architecture](docs/ARCHITECTURE.md) — clean architecture layers, multi-agent design, request lifecycle
- [Tech Stack](docs/TECH_STACK.md) — technology choices and rationale
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [API Spec](docs/API_SPEC.md)
- [Environment Variables](docs/ENVIRONMENT.md)
- [Roadmap & Milestones](docs/ROADMAP.md)
- [Development Plan / Working Agreement](docs/DEVELOPMENT_PLAN.md) — how features get built session to session

## Repository Layout
```
frontend/     Next.js dashboard (TypeScript, Tailwind, shadcn/ui)
backend/      FastAPI service (Python) — API, domain, services, infrastructure layers
agents/       AI agent implementations (orchestrator + specialists)
prompts/      Versioned agent prompt templates
database/     Migrations and seed data
docs/         Architecture, schema, API, roadmap docs (this index)
design/       UI wireframes, brand assets, design source files
assets/       Static images/media used by the app
tests/        Cross-cutting unit/integration/e2e tests
deployment/   Docker, CI/CD, IaC
```

## Getting Started
Local development instructions will be added once M0's Docker Compose skeleton lands (see [docs/ROADMAP.md](docs/ROADMAP.md)).
