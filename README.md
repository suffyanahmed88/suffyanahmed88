# Suffyan Ahmed

Full-stack engineer working on backend systems and applied AI. I build web products end to end with Python and TypeScript, and I care most about the parts that are hard to get right: data isolation, background work that survives failures, and AI features that stay within limits the model cannot change.

## Featured work

| Project | What it does | Worth a look |
|---|---|---|
| [Support Ops Agent](https://github.com/suffyanahmed88/support-ops-agent) | Investigates support tickets and pauses risky actions until a person approves them in its dashboard | Policy enforced in code rather than by the model, live runs and an audit history, 27 evaluation cases in CI that include prompt injection, refunds tested against process crashes, secret scanning and dependency audits in CI, 343 tests |
| [LLM Trace Platform](https://github.com/suffyanahmed88/llm-trace-platform) | Records what LLM apps do through a TypeScript SDK, shows cost, latency and errors in a dashboard, and evaluates prompts against versioned datasets | Queued ingest that tolerates duplicates and out-of-order data, an SDK that never throws into the host app, resumable scoring with a hard budget for the LLM judge, paired run comparisons with significance tests, 309 tests that include browser and accessibility checks |
| [Usage Billing Platform](https://github.com/suffyanahmed88/usage-billing-platform) | Meters usage, prorates plan changes, issues invoices and credit notes, collects simulated payments, reports revenue, and gives each customer a portal | Exact decimal money, invoices the database itself refuses to change, payment attempts designed never to charge twice, customers isolated by row-level security, 329 tests |
| [Realtime Collab Board](https://github.com/suffyanahmed88/realtime-collab-board) | A kanban board that several people edit at once, with live presence | A WebSocket sync server written from scratch on Yjs, single-use connection tickets, roles enforced by the server, edits kept across server restarts and retried while the database is down, 62 tests |
| [AI PR Reviewer](https://github.com/suffyanahmed88/AI-PR-Reviewer) | Reviews GitHub pull requests with an LLM and posts inline findings | Jobs claimed with row locks and expiring leases, secrets redacted before any model call, dependency checks against OSV |
| [AI Document Intelligence](https://github.com/suffyanahmed88/AI-Document-Processing-Pipeline) | Answers questions about uploaded documents, with page-level citations | Celery ingestion with retries, Qdrant vector search, structured LLM output behind swappable providers |
| [CipherVault](https://github.com/suffyanahmed88/Secret-Vault-SAAS) | Stores secrets and shares them through expiring or one-time links | AES-256-GCM at rest, Argon2id passwords, one-time reads that stay safe under concurrency |
| [Helpdesk](https://github.com/suffyanahmed88/Helpdesk-fullstack) | Customer support inbox with roles, SLAs and analytics | Layered FastAPI backend, server-side role checks, tests for access rules and SLA logic |

## Tools I work with

- **Backend:** Python, FastAPI, SQLAlchemy, Celery, Node.js, NestJS, WebSockets
- **Frontend:** TypeScript, React, Next.js, Tailwind CSS, Yjs
- **Data:** PostgreSQL, Redis, Qdrant, Supabase
- **AI:** retrieval-augmented generation, tool calling, structured output, prompt-injection defences
- **Delivery:** Docker, GitHub Actions, pytest, Vitest, Playwright, Alembic
