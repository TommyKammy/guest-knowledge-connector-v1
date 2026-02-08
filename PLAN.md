# Guest Knowledge Connector v1 Plan

## Objective

Enable each guest user to connect personal knowledge sources (starting with Google Drive) via browser OAuth and let OpenClaw retrieve only that guest's authorized content.

## v1 Scope

- Google Drive OAuth (per guest user)
- Token vault with encrypted refresh tokens
- Ingestion + chunking + embeddings + vector retrieval
- OpenClaw retrieval endpoint with citations
- n8n orchestration for connect/sync/failure handling

## Architecture Summary

- New service: `knowledge-gateway`
  - OAuth start/callback/revoke
  - sync jobs
  - retrieval API
- DB: Neon Postgres + pgvector
- Orchestration: n8n workflows
- UX: Slack link/button in `#app-dev-<guest>`

## Next 1-3 Steps

### 1) Create DB schema and migration (Neon)

- Build tables for connections, tokens, source files, chunks, sync cursors, and access logs.
- Enable pgvector and add vector index.
- File: `step-1-neon-schema.sql`

### 2) Define API contract (OpenAPI)

- Lock request/response formats for OAuth + search + sync + disconnect.
- Include internal auth headers and error model.
- File: `step-2-openapi.yaml`

### 3) Prepare n8n workflow templates

- `knowledge_connect_request`
- `knowledge_sync_scheduler`
- `knowledge_sync_failure_alert`
- `knowledge_disconnect_flow`
- File: `step-3-n8n-workflow-templates.md`

## Acceptance Criteria (v1)

- Guest can connect Google Drive from browser auth link.
- OpenClaw can answer guest queries with citations from guest-only data.
- Another guest cannot retrieve this data (enforced by server-side tenant filter).
- Sync jobs run and report status/failures to operator channel.
