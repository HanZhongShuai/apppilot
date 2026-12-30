# AppPilot

**An agent for mobile feedback / crash / release triage — with evidence, approvals and audit.**

> Building in public · target gate F10 (v0.1) and F13 (v1.0) · README will be updated as each layer ships.

## Status

- F7–F10: Agent loop, LangGraph state machine, MCP tools, human approval, evaluations and tracing
- F11–F13: production hardening, queue / idempotency / recovery, audit, cost controls

## Planned scope

- Import app reviews, crash clusters and release docs (synthetic or public data only)
- Agent retrieves evidence and produces a risk summary with citations
- Read tools by default; write tools require explicit human approval
- Idempotent ticket creation, audit log, failure recovery, cost/latency evaluation

Built on FastAPI, Next.js, PostgreSQL/pgvector, Redis, LangGraph and MCP.

Portfolio: [hanzhongshuai.github.io/ai](https://hanzhongshuai.github.io/ai/)
