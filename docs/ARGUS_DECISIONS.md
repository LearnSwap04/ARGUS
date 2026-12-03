# ARGUS — Decisions Log

> Important product and technical decisions made during ARGUS development.

| Date | Decision | Rationale | Status |
|---|---|---|---|
| 2026-08-30 | ARGUS is a personal AI work assistant with a JARVIS-inspired experience. | The project needs a focused product identity grounded in practical work support. | Accepted |
| 2026-08-30 | Use a learning-first delivery sequence. | Understanding concepts before implementation supports both quality and learning goals. | Accepted |
| 2026-08-30 | Use React, Express, MongoDB, and FastAPI as the intended stack. | Separates the web experience, application API, persistence, and AI-specific concerns. | Proposed |
| 2026-08-30 | Advanced automation is future scope. | Reliable state, permissions, and basic AI assistance must come first. | Accepted |
| 2026-08-31 | Use a monorepo-style ARGUS repository with frontend, backend, ai-service, and docs directories. | Keeps the three application layers and project documentation organized in one repository. | Accepted |
| 2026-08-31 | Build the frontend with mock data before connecting the backend. | Allows the interface and user workflow to be validated before introducing backend complexity. | Accepted |

## Decision Format

Future decisions should record:

- Date
- Decision
- Rationale
- Alternatives considered
- Status

## Rule

Do not record every small implementation detail.

Record decisions that materially affect:

- Product direction
- Architecture
- Technology choices
- Security
- Data design
- User experience
- Development methodology