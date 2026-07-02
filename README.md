# Agent Workspace

> **Give every AI agent a workspace—not just a chatbox.**

An open specification for building products in which an AI agent and a web workspace collaborate through shared state, human review, safe commits, and a complete operation history.

[English](README.md) · [简体中文](README.zh-CN.md)

## Why Agent Workspace?

Chat is a good interface for intent, but a poor interface for reviewing structured data, editing many fields, comparing changes, or approving irreversible actions.

Agent Workspace separates those responsibilities:

- The **agent** understands intent, extracts information, reasons, and proposes actions.
- The **web workspace** presents structured state and lets the user inspect and edit it.
- The **MCP + HTTP server** coordinates tools, sessions, patches, logs, and persistence.
- The **state store** gives the agent and UI one shared source of truth.
- The **user** remains in control of commits and rollbacks.

The result is a workflow that is editable, reviewable, auditable, and safer to operate.

## Status

This repository contains **Agent Workspace Specification v1.0**. It defines the required architecture, tool contracts, state model, REST interface, UI behavior, permissions, and integration tests for a conforming Agent Workspace skill.

The Chinese document contains the original full specification. This English README is the primary project introduction and implementation reference.

## Architecture

```text
Agent
  │
  │ MCP Protocol (stdio)
  ▼
MCP + HTTP Server
  ├── MCP tools ──────► State Store
  └── REST API ───────► Web Workspace
                           │
                           └──── shared state
```

Default development ports:

| Service | Port | Environment variable |
|---|---:|---|
| MCP Server / REST API | `3462` | `SKILL_PORT` |
| UI Workspace | `3461` | `UI_PORT` |

Every skill running on the same machine must use its own explicitly configured ports.

## Responsibility Boundaries

| Component | Must do | Must not do |
|---|---|---|
| Agent | Extract information, reason, propose decisions, request confirmation | Manipulate the DOM or poll UI state |
| MCP Server | Manage sessions, state, logs, tools, and REST endpoints | Perform LLM reasoning or own UI rendering |
| UI | Render state, accept edits, and submit patches | Write directly to the database or initiate commit/rollback |
| State Store | Persist session data | Decide business rules |

## Required MCP Tools

Every conforming skill implements these six tools without changing their names, core input/output structures, or error format:

| Tool | Purpose |
|---|---|
| `init_session` | Create a session and return the workspace URL |
| `preview_record` | Store an extracted record as a draft for review |
| `get_state` | Read the latest state, including all user edits |
| `update_state` | Apply a UI-submitted patch |
| `commit_record` | Persist a confirmed draft |
| `rollback_state` | Revert to the state before a selected patch |

Skills may add domain-specific tools in addition to this required set.

### Standard error response

```json
{
  "error": {
    "code": "SESSION_NOT_FOUND",
    "message": "Session session_a1b2c3 does not exist.",
    "field": null
  }
}
```

Errors use machine-readable codes, an English message, and an optional field reference.

## Core Workflow

```text
init_session
     │
     ▼
Agent extracts structured information
     │
     ▼
preview_record ─────► user reviews and edits in the workspace
     │                                │
     │                                ▼
     └────────────────────────── get_state
                                      │
                                      ▼
                         agent shows final record
                                      │
                            explicit user approval
                                      │
                                      ▼
                               commit_record
```

1. The agent calls `init_session`.
2. The agent performs extraction and reasoning itself.
3. The agent calls `preview_record` to create a draft.
4. The user reviews and edits the draft in the web workspace.
5. The UI sends each edit as a patch through `update_state`.
6. After the user says editing is complete, the agent calls `get_state`.
7. The agent displays the entire merged `currentRecord`.
8. Only after explicit approval may the agent call `commit_record`.

Rollback follows the same safety rule: the agent must obtain explicit user confirmation before calling `rollback_state`.

## Session State

```json
{
  "sessionId": "session_a1b2c3",
  "userId": "dev@example.com",
  "status": "editing",
  "currentRecordId": "draft_001",
  "records": ["draft_001"],
  "patches": ["patch_001"],
  "operationLogs": ["log_001", "log_002"],
  "createdAt": "2026-06-17T10:00:00Z",
  "updatedAt": "2026-06-17T10:05:00Z"
}
```

### State machine

```text
init ──► editing ──► committed
            │
            └──► rolled_back ──► editing
```

| State | Allowed operations |
|---|---|
| `init` | `preview_record` |
| `editing` | `preview_record`, `get_state`, `update_state`, `rollback_state` |
| `committed` | `get_state` (read-only) |
| `rolled_back` | Automatically returns to `editing` |

## Records and Patches

A record contains domain fields plus the required system fields:

```json
{
  "id": "draft_001",
  "status": "draft",
  "uncertainFields": ["category"],
  "sourceText": "Original user-provided source text.",
  "sourceUrl": "https://example.com/source",
  "createdAt": "2026-06-17T10:01:00Z",
  "updatedAt": "2026-06-17T10:05:00Z"
}
```

The agent places uncertain values in `uncertainFields`; the UI highlights them for user review.

Every user edit is represented as an atomic patch:

```json
{
  "patchId": "patch_001",
  "sessionId": "session_a1b2c3",
  "recordId": "draft_001",
  "type": "field.update",
  "field": "category",
  "before": "AI Assistant",
  "after": "Developer Tool",
  "source": "user",
  "createdAt": "2026-06-17T10:03:00Z"
}
```

Required patch types:

- `field.update`
- `field.delete`
- `tag.add`
- `tag.remove`

`get_state` returns `currentRecord` with all patches already applied. The agent must use this merged value instead of attempting to merge patches itself.

## REST API

The MCP server exposes an HTTP API in the same process for the workspace UI:

```text
Base URL: http://localhost:3462
```

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/state/:sessionId` | Read the latest session state |
| `POST` | `/update_state` | Submit a user edit as a patch |
| `GET` | `/logs/:sessionId` | Read operation logs |
| `GET` | `/health` | Check server health |

The UI may use REST for state and edits, but it must never invoke commit or rollback. Those actions remain MCP-only and confirmation-gated.

## UI Workspace Requirements

Every implementation provides four areas:

| Area | Content | Behavior |
|---|---|---|
| Source | Original text or URL | Read-only |
| Structured editor | Record fields | Editable; each change submits a patch |
| Preview | Final data to be written | Read-only and synchronized |
| Operation log | Agent, user, tool, and system actions | Read-only |

Visual conventions:

- Fields in `uncertainFields`: yellow border and a “Please confirm” label.
- Fields changed by the user: blue border.
- Committed records: grey, read-only fields.

The UI must not render the editor without a valid `sessionId`, and it must not allow edits after the session reaches `committed`.

## Permission Model

### Automatically allowed

- `init_session`
- `preview_record`
- `get_state`
- UI `POST /update_state`
- UI `GET /state/:sessionId`
- UI `GET /logs/:sessionId`

### Explicit confirmation required

- `commit_record`
- `rollback_state`

### Enforced prohibitions

- The UI cannot call `commit_record` or `rollback_state`.
- A commit is rejected unless `confirm` is exactly `true`.
- No write operation is permitted after a session has been committed.

These constraints must be enforced in code, not merely described in the agent prompt.

## Package Layout

```text
data-ingest-skill/
  skill.yaml
  instructions.md
  .env.example

  server/
    index.ts
    mcp/tools.ts
    api/routes.ts
    tools/
      init_session.ts
      preview_record.ts
      get_state.ts
      update_state.ts
      commit_record.ts
      rollback_state.ts
    db/
      mock_db.json
      state_store.json
      operation_log.json

  ui/
    index.html
    src/
      App.tsx
      components/
      state/

  schema/
    record.schema.json
    patch.schema.json
    state.schema.json

  tests/integration/
    smoke.test.ts

  examples/
```

Each skill maintains JSON Schemas for records, patches, and state. Unknown properties should be rejected where the schema defines `additionalProperties: false`.

## Quick Start

Requirements:

- Node.js 20 or newer
- pnpm 9 or newer
- Claude Desktop or Claude Code with MCP configured

```bash
git clone https://github.com/your-org/data-ingest-skill
cd data-ingest-skill
pnpm install
cp .env.example .env

# Start MCP + REST
pnpm dev:server

# Start the web workspace
pnpm dev:ui

# Run the required smoke tests
pnpm test:integration
```

Example environment:

```env
SKILL_PORT=3462
UI_PORT=3461
DATA_DIR=./server/db
```

Example MCP registration:

```json
{
  "mcpServers": {
    "data-ingest-skill": {
      "command": "node",
      "args": ["/Users/dev/skills/data-ingest-skill/server/dist/index.js"],
      "env": {
        "SKILL_PORT": "3462",
        "UI_PORT": "3461",
        "DATA_DIR": "/Users/dev/skills/data-ingest-skill/server/db"
      }
    }
  }
}
```

## Conformance Tests

A releasable skill must pass at least these six integration tests:

1. `init_session` returns a valid session ID and workspace URL.
2. `preview_record` stores the draft and makes it available through `get_state`.
3. `POST /update_state` stores a patch.
4. `get_state` returns a correctly merged `currentRecord`.
5. `commit_record` writes the confirmed record to the database.
6. `rollback_state` restores the expected prior state.

## Design Principles

- **One source of truth:** the agent and UI operate on the same state.
- **Human review by default:** structured changes are visible and editable before persistence.
- **Explicit approval for irreversible actions:** commit and rollback are never silently inferred.
- **Uncertainty is data:** agents mark uncertain fields instead of inventing confidence.
- **Auditability:** every meaningful action has an actor, timestamp, input summary, and output summary.
- **Enforced boundaries:** critical permissions live in server code, not only in prompts.

## Specification

For the original complete v1.0 specification, including every request/response example, JSON Schema, error code, and end-to-end dialogue, see:

- [Agent Workspace Specification v1.0 — 简体中文](README.zh-CN.md)

## License

No open-source license has been declared yet. The repository is publicly readable, but reuse rights remain reserved until a license is added.
