# ARGUS — Memory Model

> Defines how ARGUS stores, uses, and manages memory.

## 1. Memory Philosophy

ARGUS memory should be layered and purposeful.

Memory should help ARGUS maintain useful continuity without treating every piece of conversation as permanent truth.

ARGUS should:

- Distinguish temporary context from durable information.
- Allow the user to inspect saved memories.
- Allow the user to edit memories.
- Allow the user to remove memories.
- Surface uncertainty when appropriate.
- Avoid storing sensitive information unless there is a clear reason and consent.

---

## 2. Memory Layers

### Working Memory

Contains:

- Recent messages
- Current interaction
- Active task
- Immediate context

Lifetime:

Temporary and limited to the current interaction.

---

### Conversation Summaries

Contains:

- Compact summaries of previous conversations.
- Important context from completed conversations.

Purpose:

Allow ARGUS to continue useful conversations without retaining the entire conversation as active context.

---

### Project Memory

Contains:

- Project goals
- Important decisions
- Terminology
- Milestones
- Relevant project context

Lifetime:

Persistent within the project.

---

### User Memory

Contains stable information such as:

- Communication preferences
- Working preferences
- Other durable preferences that are appropriate to remember

User memory must be:

- Explicit
- Editable
- Removable

---

### Knowledge Retrieval

Future RAG-based retrieval can provide information from:

- Project documents
- Notes
- Approved knowledge sources

Retrieved knowledge is accessed on demand and must respect source permissions.

---

## 3. Persistent Memory Record

Initial persistent memory can contain:

- id
- ownerId
- type
- content
- source
- confidence
- createdAt
- updatedAt
- expiresAt

---

## 4. Memory Types

Possible initial types:

- user
- project
- preference
- fact

---

## 5. Memory Confidence

ARGUS should not assume every remembered fact is unquestionably true.

Memory can include a confidence value to help distinguish:

- Strongly established information
- Information inferred from context
- Information that may need confirmation

---

## 6. Memory Sources

A memory should identify where it came from when practical.

Possible sources include:

- User-provided information
- Project data
- Conversation
- Approved document
- AI inference

AI inference should not automatically become durable memory without appropriate safeguards.

---

## 7. Memory Permissions

Memory must belong to an authorized user or project.

ARGUS must not expose one user's memories to another user.

Project-related memory must respect project ownership and access controls.

---

## 8. Memory Lifecycle

A memory may be:

Created
↓
Reviewed
↓
Used
↓
Updated
↓
Expired or deleted

Not every memory needs to live forever.

---

## 9. Privacy Principles

ARGUS should:

- Collect only useful information.
- Avoid unnecessary sensitive information.
- Protect stored memory.
- Provide deletion controls.
- Respect user consent.
- Avoid exposing private memory in unrelated contexts.

---

## 10. Future Extensions

Future versions may introduce:

- Semantic memory retrieval
- Embeddings
- Vector search
- RAG
- Automatic memory suggestions
- Memory conflict detection
- Memory expiration policies

These should be introduced only after the foundational memory model is reliable.