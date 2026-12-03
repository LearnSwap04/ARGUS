# ARGUS — Roadmap

## Phase 0 — Product Clarity and Setup

Status: In Progress

### Goals

- Define the ARGUS product vision.
- Define the first user journey.
- Design the UI architecture.
- Design the technical architecture.
- Design the database model.
- Establish the repository and documentation structure.

### Exit Criteria

- Product purpose is clearly defined.
- Core entities are identified.
- Initial architecture is documented.
- Repository is initialized.
- Development workflow is established.

---

## Phase 1 — Frontend Fundamentals

Status: Upcoming

### Learn

- React components
- Props
- State
- Routing
- Responsive design
- Tailwind CSS
- Framer Motion

### Build

- ARGUS application shell
- Dashboard
- Project view
- Task interface
- Chat interface
- Mock data workflow

### Exit Criteria

The user can navigate a coherent ARGUS interface and understand the intended workflow.

---

## Phase 2 — Backend and Database

Status: Upcoming

### Learn

- Node.js
- Express
- REST APIs
- MongoDB
- Mongoose
- Validation
- Error handling

### Build

- User model
- Project APIs
- Task APIs
- Notes
- Decisions
- Progress updates

### Exit Criteria

Core work data persists and API behavior is tested.

---

## Phase 3 — Authentication and Authorization

Status: Upcoming

### Learn

- Authentication vs authorization
- JWT
- Password hashing
- Protected routes
- Security fundamentals

### Build

- Signup
- Login
- Logout
- Protected APIs
- User ownership checks

### Exit Criteria

Users can access only their authorized data.

---

## Phase 4 — Connect the Application

Status: Upcoming

### Learn

- API clients
- Loading states
- Error handling
- End-to-end data flow

### Build

Connect the React frontend to the Express backend and replace mock data with persistent data.

---

## Phase 5 — AI Service Foundation

Status: Upcoming

### Learn

- Python
- FastAPI
- LLM APIs
- Prompt design
- Context limits
- Structured outputs
- AI safety boundaries

### Build

- AI service
- Bounded chat assistance
- Summaries
- Task extraction

### Exit Criteria

AI responses use authorized project context and cannot directly change data without approval.

---

## Phase 6 — Memory and Project Intelligence

Status: Future

### Learn

- Conversation summarization
- Memory design
- Context selection
- AI evaluation

### Build

- Project summaries
- Decision records
- Progress intelligence
- User-controlled durable memories

---

## Phase 7 — RAG and Semantic Retrieval

Status: Future

### Learn

- Chunking
- Embeddings
- Vector search
- Retrieval quality
- Citations
- Permission-aware indexing

### Build

- Document ingestion
- Semantic retrieval
- Grounded responses

---

## Phase 8 — Tools, Integrations, and Agents

Status: Future

### Learn

- Tool schemas
- Authorization boundaries
- Confirmation
- Idempotency
- Observability
- Agent evaluation

### Build

Introduce safe tools and selected integrations one at a time.

---

## Phase 9 — Voice, Quality, and Deployment

Status: Future

### Learn

- Speech interfaces
- Accessibility
- Performance
- Monitoring
- Deployment
- Backups
- Operational security

### Build

- Optional voice interface
- Production deployment
- Observability
- Operational safeguards

---

## Development Rule

Every meaningful capability follows:

Learn → Understand → Design → Build → Test → Document

Advanced technologies should be introduced only after the foundation is reliable.