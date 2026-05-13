# Contributing to Nexus

## What Nexus Is

Nexus is a local-first async project management hub — an event-driven, governance-gated workstation that unifies project tracking, lab automation, and external service integration under a single owner-controlled interface. It runs entirely in the browser against local storage, with an optional FastAPI backend for filesystem and subprocess access. No data leaves the machine without explicit owner permission. Nexus is part of the OJW trifecta alongside Outpost and Javelin, forming a three-machine architecture for sovereign personal computing.

## How It Fits Into OJW

OJW is three repos on [jpuskas3](https://github.com/jpuskas3):

| Repo | Role |
|------|------|
| [outpost](https://github.com/jpuskas3/outpost) | The primary workstation UI — `project.html` 6-face dashboard, data entry, visualization |
| [javelin](https://github.com/jpuskas3/javelin) | The execution layer — oContainers, USB-C key auth gateway, peer-to-peer transport |
| [nexus](https://github.com/jpuskas3/nexus) | The integration hub — wires outpost and javelin to external services under governance |

Nexus is the connective tissue. It receives events from Outpost, dispatches jobs to Javelin containers, and is the only machine in the trifecta that talks to external APIs — always with governance approval.

## Running Locally

**Frontend only (no dependencies):**

```bash
open nexus.html
```

That's it. Nexus is pure ES modules — no build step, no bundler, no `npm install`. Open the file in any modern browser (Chrome, Firefox, Safari). All core functionality works offline.

**With backend (for Labs, scraper, filesystem features):**

```bash
pip install -r backend/requirements.txt
uvicorn nexus.backend.api.main:app --host 127.0.0.1 --port 8765 --reload
```

Then open `nexus.html`. The frontend detects the backend automatically via `/api/nexus/health`.

## Architecture Overview

The data flow is linear and enforced:

```
EventBus → LocalStore → APIGateway → GovernanceEngine → (integration or local handler)
```

- **EventBus** (`core/bus.js`) — the only communication channel between modules; no module imports another directly
- **LocalStore** (`core/store.js`) — IndexedDB-backed reactive state; single source of truth
- **APIGateway** (`core/gateway.js`) — single exit point for all data operations; routes local first, remote as fallback
- **GovernanceEngine** (`core/governance.js`) — evaluates every gateway call against the owner's policy before execution

See `docs/ARCHITECTURE.md` for full diagrams and data flow walkthroughs. See `docs/GOVERNANCE.md` for the policy model.

## How to Add a New Integration

An integration is a governance-gated module that connects Nexus to an external API.

**Step 1 — Create `integrations/{name}.js`**

Follow the singleton class pattern used by the existing integrations:

```js
import { bus }        from '../core/bus.js';
import { gateway }    from '../core/gateway.js';
import { governance } from '../core/governance.js';

class MyServiceIntegration {
  #apiKey    = null;
  #connected = false;

  async connect({ apiKey }) {
    this.#apiKey    = apiKey;
    this.#connected = await this.#testConnection();
    if (!this.#connected) throw new Error('MyService connection failed');
    this.#registerRoutes();
    bus.emit('integrations:myservice:connected', {});
    return true;
  }

  get connected() { return this.#connected; }

  async #testConnection() {
    // minimal API call to verify credentials
  }

  #registerRoutes() {
    gateway.remote('myservice', 'GET', '/data', (p) => this.fetchData(p));
  }

  async fetchData(params) { /* ... */ }
}

export const myService = new MyServiceIntegration();
export default myService;
```

**Step 2 — Follow the existing pattern**

Look at `integrations/airtable.js` as the reference implementation. Your module must:
- Use private class fields (`#`) for credentials — never store them on `window` or in `localStorage`
- Emit `integrations:{name}:connected` and `integrations:{name}:disconnected` events
- Register its remote routes via `gateway.remote()` inside `connect()`, not at module load time
- Expose a `connected` getter

**Step 3 — Add a config card in `nexus.html`**

Find the Integrations panel section and add a card following the pattern of the existing Airtable or GitHub cards. Include: name, description, credential input fields, and a Connect button that calls `yourIntegration.connect({...})`.

**Step 4 — Add a governance toggle**

In the Governance panel section of `nexus.html`, add a toggle for your integration. The toggle should call `governance.enableIntegration('myservice')` / `governance.disableIntegration('myservice')`. Add documentation for your integration to `docs/INTEGRATION_GUIDE.md`.

## How to Add a New Panel

**Step 1 — Add the section to `nexus.html`**

```html
<section class="nexus-panel" id="panel-{name}" style="display:none">
  <!-- panel content -->
</section>
```

**Step 2 — Add a nav button**

```html
<button class="nexus-nav-btn" data-panel="{name}">{Label}</button>
```

The existing panel-switching logic in `nexus.html` will handle show/hide automatically.

**Step 3 — Implement panel logic**

Add a module at `modules/{name}/index.js` (or inline in the `nexus.html` bootstrap script for simpler panels). Register any gateway routes your panel needs in the bootstrap `<script>` block.

## Governance Policy

All integrations are **deny-by-default**. The GovernanceEngine blocks any integration call until the owner explicitly enables it in the Governance panel.

**Any PR that touches the `integrations/` directory must:**
- Include or update documentation in `docs/INTEGRATION_GUIDE.md`
- Declare what data the integration reads and writes (data classification: `public`, `internal`, `confidential`, or `restricted`)
- Not register gateway routes at module load time — only after `connect()` succeeds
- Not store credentials anywhere outside IndexedDB

PRs that add new integrations without governance documentation will not be merged.

## Commit Style

```
feat(scope):   new capability
fix(scope):    bug fix
docs(scope):   documentation only
refactor(scope): no behavior change
test(scope):   tests only
```

Examples:
```
feat(integrations): add Linear integration module
fix(governance): correct wildcard matching for nested targets
docs(contributing): add panel guide
```

Scope is the subsystem: `core`, `integrations`, `ui`, `backend`, `governance`, `labs`, `docs`.

## Code Style

**JavaScript (frontend):**
- ES modules everywhere — `import`/`export`, no CommonJS
- No bundler, no transpiler, no framework — vanilla JS only in core
- Private class fields (`#field`) for any internal state
- Async/await over raw `.then()` chains
- No dependencies fetched from CDNs at runtime

**Python (backend):**
- PEP 8
- Type hints on all function signatures
- FastAPI dependency injection for shared resources
- `127.0.0.1` only — never bind to `0.0.0.0` in default config

**General:**
- No credentials, keys, or tokens in source files
- No `console.log` left in merged code (use `bus.emit` for observability)
- Keep modules small and focused — one responsibility per file
