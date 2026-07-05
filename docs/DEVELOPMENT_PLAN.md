# Development Plan & Working Agreement — CampaignPilot AI

This document codifies how work happens on this repo, session to session.

## Feature Workflow
For every new feature request, the process is:
1. **Analyze** the existing project state relevant to the feature.
2. **Explain the implementation plan** before writing code.
3. **List files** to be created or modified.
4. **Implement** the feature (production-quality code only — no placeholders where real code is feasible).
5. **Generate tests** covering the new behavior.
6. **Update documentation** affected by the change.
7. **Suggest a Git commit message**.
8. **Wait** for the next instruction — do not chain into unrelated work.

## Engineering Standards
- Clean Architecture layering is non-negotiable: domain code does not import infrastructure or API code (see [ARCHITECTURE.md](ARCHITECTURE.md)).
- SOLID principles apply to both backend services and frontend component design.
- Modify only the files a feature actually requires — no drive-by rewrites of unrelated code.
- Never regenerate the whole project for an incremental feature.
- Prefer reusable components/services over one-off implementations, but do not add abstraction for hypothetical future needs (YAGNI still applies within SOLID).
- Commits are small and scoped to one logical change.

## Testing Expectations
- Backend: Pytest (unit + integration) for every new service/endpoint.
- Frontend: Vitest/RTL for components with logic; skip trivial presentational components.
- Agents: golden-set evaluation tests (fixed input briefs → assert structural properties of output, since LLM output text itself is non-deterministic).
- E2E (Playwright): added at milestone boundaries (see [ROADMAP.md](ROADMAP.md)), not for every micro-feature.

## Documentation Expectations
Each feature PR updates the relevant doc(s) among:
- [ARCHITECTURE.md](ARCHITECTURE.md) — if the shape of the system changes
- [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) — if tables/columns change
- [API_SPEC.md](API_SPEC.md) — if endpoints change
- [ENVIRONMENT.md](ENVIRONMENT.md) — if new config/secrets are introduced
- `README.md` in the relevant subfolder (frontend/backend/agents) for local dev instructions

## Security Baseline
- No secrets committed to git, ever — `.env.example` only, real values stay local/in secret manager.
- Any credential accidentally shared in chat or committed is treated as compromised and rotated immediately, not just removed from the file.
- Platform access tokens (`social_accounts.access_token`/`refresh_token`) are encrypted at rest with a dedicated key (see [ENVIRONMENT.md](ENVIRONMENT.md)).

## Milestone Discipline
Work proceeds milestone by milestone per [ROADMAP.md](ROADMAP.md). A milestone is not "done" until its exit criteria are demoable, not just code-complete.
