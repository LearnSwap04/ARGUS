# ARGUS — Architecture

> Technical architecture for the ARGUS personal AI work assistant.

## 1. System Overview

ARGUS consists of four primary layers:

1. React frontend
2. Node.js + Express backend
3. MongoDB + Mongoose persistence
4. Python + FastAPI AI service

## 2. High-Level Flow

User
↓
React Frontend
↓
Node.js + Express API
↓
MongoDB

For AI assistance:

React
↓
Express
↓
FastAPI
↓
LLM API

## 3. Frontend

Technology:

- React
- JavaScript / TypeScript
- Tailwind CSS
- Framer Motion

Responsibilities:

- User interface
- Navigation
- Project workspace
- Task management
- Chat interface
- API communication
- Loading and error states

The frontend must not directly access MongoDB or contain secret API keys.

## 4. Backend

Technology:

- Node.js
- Express
- Mongoose

Responsibilities:

- Authentication
- Authorization
- REST APIs
- Business logic
- Validation
- Database access
- AI-service orchestration

The backend is the primary application security boundary.

## 5. Database

Technology:

- MongoDB
- Mongoose

Initial entities:

- User
- Project
- Task
- Note
- Decision
- Progress Update
- Conversation
- Memory

## 6. AI Service

Technology:

- Python
- FastAPI

Responsibilities:

- AI-specific APIs
- Prompt/context assembly
- LLM API communication
- Structured AI responses
- Future RAG
- Future tool calling
- Future agent workflows

The AI service receives only relevant, authorized context.

## 7. Security Principles

- Never store plaintext passwords.
- Keep secrets in environment variables.
- Enforce authorization on the backend.
- Do not expose LLM API keys to the frontend.
- Validate incoming data.
- Apply least-privilege access.
- Require confirmation for consequential actions.

## 8. Development Principle

Learn → Understand → Design → Build → Test → Document

New technologies should be introduced only when their purpose in ARGUS is understood and justified.