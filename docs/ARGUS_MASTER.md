# ARGUS — Personal AI Assistant

> **Master document · Single source of truth**  
> Status: Foundation and planning  
> Last updated: August 30, 2026

## 1. Vision

ARGUS is a personal, JARVIS-inspired AI work assistant: a dependable system that helps its user understand, organize, execute, and reflect on meaningful work.

It should go beyond a chat window. ARGUS will maintain context about projects, tasks, goals, decisions, and progress; turn conversations into useful action; and present information through a polished, calm interface. The goal is not to imitate a fictional assistant—it is to build a genuinely useful, private-by-design work companion while learning the technologies behind it.

## 2. Purpose

ARGUS exists to reduce the friction between an idea and steady progress. It should help the user:

- Capture ideas, tasks, notes, and decisions quickly.
- See what matters now across active projects.
- Break work into understandable next actions.
- Preserve useful context instead of repeatedly asking the same questions.
- Summarize progress, risks, and blockers.
- Use AI responsibly to reason, retrieve knowledge, and take approved actions.

## 3. Product Concept: JARVIS-like Work Tracking

ARGUS is envisioned as a conversational work command center. A user can speak or type naturally—for example, “What should I focus on today?”, “Add this to the website project,” or “Summarize where we left off”—and ARGUS can combine conversation, saved project state, and approved tools to respond with useful, grounded help.

Its “JARVIS-like” quality comes from continuity and initiative, not uncontrolled autonomy. ARGUS should know the relevant context, make clear suggestions, and ask for confirmation before actions with consequences.

## 4. Core Capabilities

### Project and task management

- Create and organize projects, goals, tasks, milestones, priorities, due dates, and tags.
- Track status such as planned, in progress, blocked, completed, or archived.
- Convert a conversation into structured tasks and next actions after user confirmation.
- Show project summaries, timelines, and daily focus views.

### Intelligent work assistance

- Answer questions using conversation context and approved project knowledge.
- Create concise plans, checklists, summaries, and progress reports.
- Identify incomplete work, blockers, dependencies, and potential next steps.
- Keep a decision record so important choices have context and rationale.

### Memory and knowledge

- Remember stable user preferences and relevant project facts.
- Retrieve relevant notes and documents when answering questions.
- Distinguish durable facts from temporary chat context.
- Allow the user to inspect, edit, or remove saved memories.

### Conversation and voice

- Provide a responsive, visually polished chat experience.
- Support typed interaction first; add voice input/output later.
- Maintain transparent citations or links to the project context used in important answers.

### Integrations (future)

- Connect selectively to calendars, email, task platforms, cloud storage, repositories, and other work tools.
- Treat integrations as permissioned tools, never as unrestricted access.

## 5. Product Principles

1. **Useful before impressive.** Solve real workflow problems before adding novelty.
2. **User remains in control.** ARGUS proposes; the user approves meaningful actions.
3. **Context must be explainable.** Important answers should be traceable to stored facts, documents, or current project state.
4. **Privacy and security are product features.** Collect only what is needed and protect it carefully.
5. **Build while learning.** Understand a concept before introducing it into the system.
6. **Start simple; earn complexity.** Add agents, integrations, and advanced automation only when the fundamentals work well.

## 6. Learning and Delivery Method

Every meaningful capability follows this sequence:

**Learn → Understand → Design → Build → Test → Document**

| Stage | Outcome |
| --- | --- |
| Learn | Define the concept and vocabulary. |
| Understand | Explain why ARGUS needs it, how it works, and its trade-offs. |
| Design | Decide the architecture, data flow, interfaces, and safeguards. |
| Build | Implement the smallest useful version. |
| Test | Verify normal paths, failures, security, and user experience. |
| Document | Record how it works, decisions made, and what comes next. |

**Rule:** We do not implement a technology merely because it is fashionable. Before adding RAG, agents, voice, an integration, or any advanced feature, we first learn and design it in the context of ARGUS.

## 7. Current Scope vs. Future Scope

### Current scope: the foundation

- A modern web interface for projects, tasks, and conversational work assistance.
- Secure user authentication and a clear data model.
- Backend APIs for projects, tasks, notes, and project state.
- A Python AI service that can use an LLM API for bounded, well-defined assistance.
- Basic persistent memory and a transparent decision/progress record.
- Testing, documentation, and a disciplined development workflow.

### Future scope: add only after the foundation is solid

- Retrieval-Augmented Generation (RAG) over project documents and notes.
- Embeddings and vector search for semantic retrieval.
- Tool calling for user-approved actions.
- Specialized AI agents and multi-step workflows.
- Voice input and spoken responses.
- Calendar, email, GitHub, storage, and productivity-tool integrations.
- Advanced analytics, proactive briefings, mobile support, and deployment scaling.

## 8. High-Level Architecture

```text
User
  │
  ▼
React Web App
  │  ├─ Project/task workspace
  │  ├─ Chat and future voice UI
  │  └─ Authentication-aware API client
  ▼
Node.js + Express API
  │  ├─ JWT authentication and authorization
  │  ├─ Projects, tasks, notes, decisions, progress
  │  ├─ Integration and tool permission boundary
  │  └─ API orchestration
  ▼
MongoDB + Mongoose
  │
  └──────────────► Python + FastAPI AI Service
                    ├─ LLM API access
                    ├─ Prompt/context assembly
                    ├─ Future RAG retrieval
                    ├─ Future tool calling and agents
                    └─ Safety and response validation
```

### Data flow

1. The user works in the React interface.
2. The Express API authenticates the user and reads/writes application data in MongoDB.
3. When AI assistance is needed, the API provides only the relevant, authorized context to the FastAPI service.
4. The AI service calls an LLM API and, later, approved retrieval or tools.
5. Results return to the interface with clear boundaries between suggestions, retrieved information, and completed actions.

## 9. Technology Stack

| Layer | Planned technology | Role |
| --- | --- | --- |
| Frontend | React | Interactive web application. |
| Frontend language | JavaScript / TypeScript | Start with a deliberate choice; TypeScript is preferred as complexity grows. |
| Styling | Tailwind CSS | Fast, consistent, responsive styling. |
| Motion | Framer Motion | Purposeful interface animation and feedback. |
| API backend | Node.js + Express | Authentication, business logic, CRUD APIs, and orchestration. |
| Database | MongoDB + Mongoose | Flexible persistence for users, projects, tasks, notes, and state. |
| Authentication | JWT | Token-based authentication, paired with secure password handling and authorization checks. |
| AI service | Python + FastAPI | AI-specific APIs, orchestration, retrieval, and future agent workflows. |
| LLM layer | LLM APIs | Natural-language reasoning, summarization, structured output, and assistance. |
| Retrieval (future) | RAG, embeddings, vector search | Ground responses in approved project knowledge. |
| Automation (future) | Tool calling and agents | Carry out bounded, user-approved workflows. |
| Interaction (future) | Speech-to-text and text-to-speech | Voice input and output. |

## 10. Core Data and State Model

ARGUS should represent work as structured state—not only as chat history.

### Essential entities

- **User:** profile, preferences, authentication, consent settings.
- **Project:** purpose, status, goals, dates, tags, and high-level context.
- **Task:** title, description, status, priority, due date, dependencies, owner, and linked project.
- **Note / knowledge item:** source content, links, tags, and permissions.
- **Decision:** what was decided, why, alternatives considered, owner, and date.
- **Progress update:** accomplishments, current state, blockers, and next steps.
- **Conversation:** messages, summaries, and links to relevant entities.
- **Memory record:** a carefully scoped durable fact, preference, or project insight.

### Project/task state

Suggested task states: `inbox`, `planned`, `in_progress`, `blocked`, `review`, `completed`, and `archived`.

Suggested project states: `idea`, `planning`, `active`, `on_hold`, `completed`, and `archived`.

State changes should be explicit, timestamped, and attributable to either the user or an approved ARGUS action.

## 11. Memory Model

ARGUS memory should be layered and purposeful:

| Memory type | Contents | Lifetime / control |
| --- | --- | --- |
| Working memory | Recent messages and the active task. | Temporary; limited to the current interaction. |
| Conversation summaries | Compact summaries of past discussions. | Kept while useful; user can review or delete. |
| Project memory | Goals, decisions, terminology, milestones, and context. | Persistent within the project. |
| User memory | Stable preferences such as communication style or working hours. | Explicit, editable, and removable. |
| Knowledge retrieval | Documents and notes found through future RAG. | Retrieved on demand; governed by source permissions. |

Memory should never be treated as unquestionable truth. ARGUS should surface uncertainty, let the user correct it, and avoid storing sensitive information unless there is a clear reason and consent.

## 12. AI, RAG, Tool Calling, and Agents

### LLM assistance

LLM APIs will provide natural-language capabilities: asking clarifying questions, summarizing, drafting plans, extracting structured tasks, and explaining information. Outputs should be constrained and validated when the system expects structured data.

### RAG: Retrieval-Augmented Generation (future)

RAG enables ARGUS to answer from approved external or project-specific material instead of relying solely on the model’s general knowledge.

Planned lifecycle:

1. Ingest authorized documents or notes.
2. Split content into meaningful chunks and create embeddings.
3. Store embeddings in a vector-search-capable store.
4. Retrieve the most relevant chunks for a question.
5. Provide retrieved context to the LLM and cite the source in the answer.

### Embeddings and vector search (future)

Embeddings are numerical representations of meaning. Vector search helps find text that is semantically related to a question, even when it uses different words. They are useful for knowledge retrieval, not a substitute for careful data modeling or permissions.

### Tool calling (future)

Tool calling lets an LLM request a well-defined system action—such as creating a task or fetching a calendar event. ARGUS must validate every request, enforce authorization, show consequences where appropriate, and require confirmation for consequential actions.

### Agents (future)

An agent is a bounded workflow that can plan, use approved tools, evaluate results, and continue toward a defined goal. Agents will be introduced only after single-step tool calls are reliable, observable, testable, and safe.

## 13. Security and Privacy

- Use secure password hashing; never store plaintext passwords.
- Use JWTs carefully: short-lived access tokens, secure storage, expiration, and server-side authorization on every protected request.
- Enforce user ownership and project-level access controls in the API, not only in the interface.
- Validate and sanitize all input; use safe database query patterns and rate limiting.
- Keep secrets in environment configuration, never in source code or client bundles.
- Apply least-privilege permissions to LLM contexts, tools, integrations, and data retrieval.
- Log security-relevant events without exposing private content or secrets.
- Make memory, data export, and deletion controls visible to the user.
- Require confirmation for external actions, destructive actions, and high-impact automations.

## 14. Phase-Wise Learning and Development Roadmap

### Phase 0 — Product clarity and setup

**Learn:** product requirements, user stories, Git, development environment, and basic architecture.  
**Build:** repository structure, initial documentation, UI sketches, and a minimal development setup.  
**Exit criteria:** the purpose, initial scope, core entities, and first milestone are written down.

### Phase 1 — Frontend fundamentals

**Learn:** React components, state, props, routing, responsive design, Tailwind CSS, and Framer Motion.  
**Build:** a polished static dashboard, project view, task list, and chat layout using mock data.  
**Exit criteria:** the user can navigate a coherent interface and understand the intended workflow.

### Phase 2 — Backend and database fundamentals

**Learn:** Node.js, Express routing, REST APIs, MongoDB documents, Mongoose schemas, validation, and error handling.  
**Build:** CRUD APIs and persistence for users, projects, tasks, notes, decisions, and progress updates.  
**Exit criteria:** core work data survives refreshes and API behavior is tested.

### Phase 3 — Authentication and authorization

**Learn:** authentication vs. authorization, JWT, password hashing, protected routes, and security basics.  
**Build:** signup/login/logout flow, protected API endpoints, user ownership checks, and secure error handling.  
**Exit criteria:** each user can access only their own authorized data.

### Phase 4 — Connect the application

**Learn:** API clients, loading/error states, optimistic updates where appropriate, and end-to-end data flow.  
**Build:** connect React to Express; replace mock data with real project and task workflows.  
**Exit criteria:** a user can manage projects and tasks through the complete stack.

### Phase 5 — AI service foundation

**Learn:** Python, FastAPI, LLM APIs, prompt design, token/context limits, structured outputs, and AI safety boundaries.  
**Build:** a separate FastAPI service for bounded chat assistance, summaries, and task extraction.  
**Exit criteria:** AI responses use authorized project context and do not directly change data without approval.

### Phase 6 — Memory and project intelligence

**Learn:** conversational summarization, memory design, context selection, and evaluation.  
**Build:** project summaries, decision records, progress updates, and user-controlled durable memories.  
**Exit criteria:** ARGUS can resume work with accurate, inspectable context.

### Phase 7 — RAG and semantic retrieval

**Learn:** chunking, embeddings, vector search, retrieval quality, citations, and permission-aware indexing.  
**Build:** document ingestion and retrieval for approved project knowledge.  
**Exit criteria:** answers are grounded in relevant source material with references.

### Phase 8 — Tools, integrations, and agents

**Learn:** tool schemas, authorization boundaries, confirmations, idempotency, observability, and agent evaluation.  
**Build:** one safe tool at a time, followed by selected integrations and bounded workflows.  
**Exit criteria:** every action is understandable, permissioned, logged, and reliably testable.

### Phase 9 — Voice, quality, and deployment

**Learn:** speech interfaces, accessibility, performance, monitoring, deployment, backups, and operational security.  
**Build:** optional voice experience, production readiness, observability, and deployment.  
**Exit criteria:** ARGUS is stable, secure, accessible, and useful in daily work.

## 15. Decisions Log

Record decisions here as ARGUS evolves.

| Date | Decision | Rationale | Status |
| --- | --- | --- | --- |
| 2026-08-30 | ARGUS is a personal AI work assistant with a JARVIS-inspired experience. | The project needs a focused product identity grounded in practical work support. | Accepted |
| 2026-08-30 | Use a learning-first delivery sequence. | Understanding concepts before implementation supports both quality and learning goals. | Accepted |
| 2026-08-30 | Use React, Express, MongoDB, and FastAPI as the intended stack. | Separates the web experience, application API, persistence, and AI-specific concerns. | Proposed / to validate during setup |
| 2026-08-30 | Advanced automation is future scope. | Reliable state, permissions, and basic AI assistance must come first. | Accepted |

## 16. Progress Log

### Current status

- Project identity and initial direction established.
- Initial architecture and technology options identified.
- Learning-first development methodology established.
- No implementation has begun yet.

### Current milestone

**Phase 0: Product clarity and setup**

## 17. Immediate Next Steps

1. Review this master document and adjust the vision in your own words.
2. Define the first user journey: create a project, add tasks, update progress, and ask ARGUS for a summary.
3. Decide whether the initial frontend will use JavaScript or TypeScript (recommended: TypeScript if learning it is acceptable).
4. Set up the repository and write the initial data models for User, Project, Task, Note, Decision, and Progress Update.
5. Design the first static React screens before connecting any backend or AI service.
6. Create separate documents as the project grows: `ARGUS_ARCHITECTURE.md`, `ARGUS_ROADMAP.md`, `ARGUS_DECISIONS.md`, `ARGUS_MEMORY.md`, and `ARGUS_PROGRESS.md`.

## 18. Definition of Early Success

ARGUS has achieved its first meaningful milestone when a user can securely sign in, create a project, manage its tasks and state, record a decision or progress update, and ask the assistant for a grounded summary of what to do next.

---

This document is intentionally living documentation. Update it whenever the product direction, architecture, roadmap, or a material technical decision changes.
