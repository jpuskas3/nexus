# Nexus — Project Overview

## The Problem

Cloud project management tools make a trade: convenience in exchange for control. Your tasks, your project structure, your team communication, your integrations — all of it lives on someone else's server, subject to their retention policies, their pricing changes, their outages, and their data processing agreements. When the service changes its terms or shuts down, you negotiate from a position of dependency.

This is fine for many workflows. It's not fine for a certain class of work: projects that require operational security, long-term archival, offline-first reliability, or simply the guarantee that your data model doesn't change without your consent.

The OJW architecture is built for that class of work.

## The OJW Architecture

OJW is three machines, three repos, one coherent system:

**Outpost** — the primary workstation. This is where work is entered, visualized, and managed. The `project.html` dashboard presents six faces: a project hub, a task board, a data view, a lab interface, a network view, and a settings surface. Outpost is the human interface layer.

**Javelin** — the execution layer. Javelin runs oContainers: isolated, composable compute units that can be started, stopped, and monitored. Javelin also manages the USB-C hardware key gateway — a physical authentication requirement for sensitive operations. No key, no execution. Javelin handles peer-to-peer transport between machines.

**Nexus** — the integration hub. Nexus is where external services connect to the local system. It runs in the browser as a reactive single-page app backed by IndexedDB, with an optional FastAPI backend for filesystem and subprocess access. Every outbound connection goes through Nexus's GovernanceEngine, which evaluates it against the owner's policy before allowing it to proceed.

The three machines are physically separate. Outpost is the daily driver. Javelin is the execution environment. Nexus runs on either, or on a dedicated machine. They communicate through Javelin's transport layer — not through a central server.

## Why Local-First

Local-first means the local machine is the source of truth. Remote services are optional synchronization targets, not the authoritative store.

Practical consequences:
- The system works offline, always. No internet dependency for core operations.
- Data survives service shutdowns. Your IndexedDB is yours; export it anytime.
- Latency is zero for local operations. No round-trip to a server for a task update.
- Privacy is structural, not policy-based. Data that never leaves the machine cannot be breached remotely.

Nexus implements local-first through LocalStore (IndexedDB with reactive bindings) and a Service Worker that caches all assets and queues mutations while offline. When connectivity returns, mutations sync in the background.

## Why Owner Sovereignty

Every integration in Nexus is deny-by-default. The GovernanceEngine sits between the API Gateway and every outbound call. No data leaves the machine until the owner explicitly enables the integration — not at install time, not on first launch, not via a defaults-to-on toggle buried in settings. It requires a deliberate action in the Governance panel.

Every gateway call is logged to an audit trail in IndexedDB. The owner can see exactly what data went where and when. The audit log is local-only and exportable as JSON.

This is not a privacy theater feature. It's a structural constraint: the code path for an outbound call cannot execute without passing through `governance.allow()`. If the policy says deny, the call is blocked and logged, regardless of what the integration module wants to do.

The policy format is a JSON document that can be version-controlled, exported, and reproduced across machines. Your governance configuration is as auditable as your code.

## Why Physical Key Auth

The USB-C key requirement in Javelin exists because software authentication has a fundamental weakness: it can be automated. A process running on the machine can authenticate programmatically. A physical key cannot be automated — it requires a human who has the key to be present and willing.

For operations that should require deliberate human action — launching production workloads, pushing to live environments, enabling high-trust integrations — physical presence verification is a meaningful control. It converts "someone with access to the machine" into "someone with access to the machine and the physical key."

This is borrowed from HSM (Hardware Security Module) patterns used in financial infrastructure, simplified for personal workstation use.

## What This Solves That Cloud Tools Don't

| Problem | Cloud tools | OJW |
|---------|-------------|-----|
| Offline operation | Degraded or broken | Full functionality |
| Data portability | Export when you remember to | Always local; export anytime |
| Integration control | All-or-nothing permissions | Per-integration, per-call governance |
| Audit trail | Vendor-controlled, often opaque | Local, always accessible, exportable |
| Physical auth for sensitive ops | Not possible | USB-C key via Javelin |
| Multi-machine coordination | Requires cloud intermediary | Peer-to-peer via Javelin transport |
| Long-term archival | Depends on vendor | IndexedDB + local filesystem |

The trade is real: OJW requires more setup than signing up for a SaaS tool. It does not have a hosted option. You run it, you own it, you maintain it. If that trade is wrong for your workflow, it is the wrong tool.

If that trade is right — if you need the control, the offline reliability, the auditability, or the physical security properties — then this architecture is designed specifically for you.

## How to Get Involved

The codebase is open. The fastest path to contributing is:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) — covers architecture, code style, and the governance requirement for integration PRs
2. Check [ROADMAP.md](ROADMAP.md) — Phase 3 items are explicitly open for external contributions
3. Open an issue before starting significant work — especially for anything that touches the core layer or governance model

The most immediately useful contributions are in Phase 3: real-time sync, Airtable bidirectional testing, and GitHub two-way issue sync. These don't require understanding the full OJW architecture — they're bounded to the Nexus integration and core layers.

If you have a specific integration or workflow requirement (the roadmap references Paul's requirements as an open item), open an issue describing the use case. The architecture is designed to accommodate new integrations without touching the core.
