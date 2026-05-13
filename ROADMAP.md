# Nexus Roadmap

## Phase 1 — Core (DONE)

The foundation is built and running.

**Core layer:**
- EventBus (`core/bus.js`) — async pub/sub, replay log, middleware, pause/resume
- LocalStore (`core/store.js`) — IndexedDB-backed reactive state, 10 namespaces
- APIGateway (`core/gateway.js`) — local-first routing, remote fallback, retry, telemetry
- GovernanceEngine (`core/governance.js`) — deny-by-default policy engine, full audit trail
- Service Worker (`core/worker.js`) — cache-first offline support, background sync queue

**Integrations (stubs wired, governance-gated):**
- Airtable (`integrations/airtable.js`) — bidirectional sync, auto-poll, push/pull
- AI / Claude (`integrations/ai.js`) — ask, summarize, generateTasks, stream
- GitHub (`integrations/github.js`) — issue sync, CI status, workflow dispatch
- Portals (`integrations/portals.js`) — generic REST connector, no-code portal registration

**UI:**
- `nexus.html` reactive SPA — 10 panels: Dashboard, Projects, Library, Labs, Networks, Media, Maps, Integrations, Governance, Settings
- Kanban task board, governance policy editor, audit log viewer, integration config cards

**Backend:**
- FastAPI backend (`backend/api/main.py`) — 15 endpoints covering projects, tasks, labs, scraper, webhooks, system info
- Binds to `127.0.0.1:8765` only

---

## Phase 2 — OJW Integration (IN PROGRESS)

Wiring the three machines together.

- [ ] Wire nexus into outpost's `project.html` 6-face dashboard — nexus panels embed as faces or feed the dashboard's data layer
- [ ] Connect Javelin oContainers to the nexus Labs panel — real start/stop/status via Javelin gateway instead of stub subprocess calls
- [ ] Compiler node job dispatch from nexus Labs — trigger build/compile jobs on the compiler machine through Javelin's transport
- [ ] USB-C key auth integration — Labs and Governance-sensitive actions require key presence via Javelin's auth gateway

These are internal tasks. If you want to contribute to Phase 2, open an issue first — coordination with the Javelin and Outpost repos is required.

---

## Phase 3 — Collaboration Layer (OPEN — contributions welcome)

This is where external contributors can make the most impact.

- [ ] **Real-time multi-user** — two nexus instances sync state via Javelin gateway; EventBus events replicated peer-to-peer with conflict resolution
- [ ] **Shared governance policies** — export/import policy files between machines; owner retains veto on any incoming policy fragment
- [ ] **Paul's integration requirements** — TBD based on domusgpt's workflow; open an issue to discuss
- [ ] **Airtable bidirectional sync — fully tested** — current implementation needs end-to-end test coverage with a real Airtable base; edge cases around conflict resolution and deleted records
- [ ] **GitHub issues ↔ tasks two-way sync** — currently one-directional (import only); need change detection and push-back when tasks are updated locally

If you're picking up a Phase 3 item, check open issues first. If no issue exists, open one before starting work.

---

## Phase 4 — Crystallization (FUTURE)

Long-term architectural direction. Not accepting PRs yet — design not finalized.

- Each oContainer becomes a standalone deployable module — importable independently without the full nexus runtime
- `nexus.html` available as a desktop app — Tauri (preferred) or Electron wrapper for file system access without the FastAPI backend
- Encrypted peer-to-peer sync between trusted machines — owner-to-owner only, no relay server, using Javelin's transport layer
- Plugin SDK for third-party oContainers — defined interface for community-built panels and integrations that pass governance review

---

## Contributing to the Roadmap

Phase 3 items are the right entry point for external contributors. See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow. For anything Phase 4 or architectural in scope, open an issue for discussion before writing code.
