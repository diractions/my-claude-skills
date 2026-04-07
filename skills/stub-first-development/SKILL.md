---
name: stub-first-development
description: Apply stub-first, outside-in development when building any new module, service, component, API endpoint, or system layer. Use this skill whenever the user is starting a new feature, system integration, or multi-layer application — especially when they want the full system wired up and testable early, before internal implementations are complete. Trigger phrases include: "start building", "new service", "new API", "add a module", "connect the frontend to", "scaffold", "wire up", "integrate with", or any time a new layer of a system needs to exist before it's fully implemented. Also trigger when the user shows a sketch, mockup, or HTML prototype and wants to start connecting it to real or placeholder data.
---

# Stub-First, Outside-In Development

This skill enforces a **stub-first, outside-in** development approach. The goal is to have the entire system wired together and end-to-end testable as early as possible — before any individual layer is fully implemented. Integration surprises are caught early, not at the end.

> **Core principle**: The system should run from day one. Every layer exists as a real (if shallow) participant. No layer waits for another to be "ready."

# Mental Model

Think in **vertical slices**, not horizontal layers.

❌ **Wrong order** (layer-first): Build the database schema → build the data access layer → build the service logic → build the API → build the UI → integrate → discover problems.

✅ **Right order** (outside-in): Define the contract (interface/API shape) → stub every layer with minimal real behavior → wire everything together → verify data flows end-to-end → fill in implementations one by one while the system keeps running.

The dashboard example: you have an HTML prototype. You don't wait for the data API to be "done." You immediately wire the dashboard to a real API endpoint that returns hardcoded or generated stub data in the correct shape. The dashboard is live and testable on day one.

---

# The Three-Phase Approach

### Phase 1 — Define Contracts First

Before writing any implementation, define the interfaces/contracts between every layer. These are the source of truth that stubs are built against.

For each boundary in the system, define:
- **API shape**: request/response schema (JSON, TypeScript types, OpenAPI spec, Pydantic models, etc.)
- **Data shape**: what a "record" looks like at each layer
- **Error shape**: how failures propagate across the boundary
- **Behavioral contract**: what the caller can assume (idempotency, pagination, ordering, etc.)

**Output artifacts of Phase 1:**
- OpenAPI/AsyncAPI spec, or equivalent schema file
- TypeScript interfaces / Pydantic models / dataclasses — whatever fits the stack
- A one-page contract summary per service boundary

> Do not start stubbing until contracts are sketched. The stub is only as good as the contract it represents.

### Phase 2 — Stub Every Layer Immediately

With contracts in hand, create a stub for every layer simultaneously. A stub is a real, running implementation with minimal internal logic. It satisfies the contract at its boundary.

**Stub rules:**
1. **A stub must be reachable** — it runs, listens, and responds. No "coming soon" placeholders.
2. **A stub must return the correct shape** — same schema as the real implementation will return.
3. **A stub should be obviously fake** — use recognizable fake data (`"name": "Stub User"`, `revenue: 42000`, timestamps in the past). Never silently pass fake data off as real.
4. **A stub must handle the happy path** — at minimum one working request-response cycle.
5. **A stub should handle errors gracefully** — return proper error shapes, not uncaught exceptions.
6. **A stub must be replaceable** — the rest of the system must not know or care when the real implementation replaces it.

**Common stub patterns by layer type:**

| Layer | Stub technique |
|---|---|
| REST API endpoint | Return hardcoded JSON matching the agreed schema |
| GraphQL resolver | Return static fixture object |
| Database / ORM | In-memory dict/array; no actual DB required |
| External service (email, payments) | Log-only stub; always returns success |
| Message queue consumer | Synchronous function call; no broker required |
| Auth / permissions | Pass-through; treat all requests as authenticated |
| Frontend data fetch | `fetch()` pointing to stub API or local JSON file |
| Background job / worker | Runs inline synchronously for now |

### Phase 3 — Wire Everything Together Before Filling In

Once all stubs exist, wire the full stack end-to-end. Run it. Exercise it. At this point you should be able to:

- Open the UI and see data rendering (even if fake)
- Call the top-level API and see a response that traversed all layers
- Trigger an error and see it propagate correctly to the caller
- Run an integration test that exercises the full path

Only after the integrated system is running do you begin replacing stubs with real implementations — **one layer at a time**, keeping everything else running throughout.

---

## Stub Quality Standards

A stub is not an excuse for sloppy code. Hold stubs to these standards:

- **Correct types**: If the contract says `number`, return a number — not a string.
- **Realistic ranges**: Fake revenue should be plausible (`42000`, not `1` or `999999999`).
- **Correct cardinality**: If the real endpoint returns a list, the stub returns a list (even if it has one item).
- **Pagination shape**: If the real endpoint will paginate, the stub response includes pagination metadata now.
- **Latency simulation** (optional but valuable): Add a small artificial delay to simulate real I/O so the UI handles loading states correctly from day one.
- **Named constants for fake data**: Don't scatter magic strings. Group stub data in a `stubs/` or `fixtures/` file.

---

## File & Folder Conventions

Organize stubs so they're easy to find and easy to replace:

```
src/
  api/
    routes/
      users.ts          ← real router (thin, delegates to service)
    stubs/
      users.stub.ts     ← stub service (replace when ready)
  services/
    users.service.ts    ← will be real; currently delegates to stub
  db/
    users.repo.ts       ← will be real; currently in-memory
  fixtures/
    users.fixtures.ts   ← shared fake data used across stubs and tests
```

Naming convention: `*.stub.ts` / `*.stub.py` makes stubs grep-able. Remove this suffix when the implementation is real — this is your progress tracker.

---

## Testing Strategy

The outside-in approach enables a specific testing pyramid:

```
         [E2E / Integration]
          Run from day one.
          Tests the wired system.
          Stubs are perfectly valid collaborators.

       [Contract Tests]
        Verify each stub satisfies
        the agreed interface/schema.
        Run these before replacing any stub.

     [Unit Tests]
      Written when replacing a stub
      with a real implementation.
      Don't write unit tests for stubs —
      stubs are already trivially correct.
```

**Key rule**: Write integration tests against the wired system *before* writing unit tests for individual layers. If integration is broken, unit tests are irrelevant.

**Test file placement:**
```
tests/
  integration/
    dashboard-data-flow.test.ts   ← tests full stack from UI fetch to stub API
  contracts/
    users-api.contract.test.ts    ← validates stub response shape vs schema
  unit/                           ← added progressively as stubs are replaced
```

---

## Replacing Stubs: The Progression Checklist

When you're ready to replace a stub with a real implementation:

- [ ] Contract tests pass against the stub (baseline)
- [ ] Real implementation written
- [ ] Contract tests pass against the real implementation
- [ ] Integration tests still pass with real implementation in place
- [ ] Stub file deleted (or archived in `stubs/archive/`)
- [ ] Any hardcoded fixture references removed from integration tests
- [ ] If behavior changed (e.g., real latency, real errors), update integration tests

Never delete a stub without verifying contract tests pass on the replacement first.

---

## Communication & Transparency

When building with this approach, always tell the user explicitly:

1. **What's stubbed** — list every layer that is currently a stub.
2. **What the contract is** — show the agreed data shape.
3. **What "done" looks like** — what needs to happen for the stub to be replaced.

Example inline comment pattern:
```typescript
// STUB: Returns hardcoded user data.
// Replace with: UsersRepository.findById(id) once DB schema is finalized.
// Contract: must return UserDTO shape (see types/user.dto.ts)
```

This makes it trivial for any developer (or Claude in a future session) to know what's real and what isn't.

---

## Anti-Patterns to Reject

| Anti-pattern | Why it's wrong |
|---|---|
| "We'll integrate at the end" | Integration failures discovered late are expensive and demoralizing |
| Returning `null` or `{}` from a stub | Violates the contract; downstream code will break in ways that mask the real problem |
| Skipping the contract definition | Stubs built without contracts drift; replacement causes breakage |
| Writing unit tests for stubs | Waste of time; stubs are intentionally trivial |
| Mocking at the unit test level only | Doesn't validate actual integration — false confidence |
| Making the UI depend on the stub being fake | If the UI has `if (data.name === "Stub User")` — that's a bug |
| One giant stub file | Makes replacement hard; split by domain |

---

## Quick-Start Checklist for a New System

When starting any new module, service, or integration:

- [ ] Identify all system boundaries (UI ↔ API, API ↔ service, service ↔ DB, service ↔ external)
- [ ] Define the contract at each boundary (schema, types, error shapes)
- [ ] Create a stub for every layer that doesn't exist yet
- [ ] Wire everything together
- [ ] Verify end-to-end data flow (manually or via integration test)
- [ ] Write contract tests against current stubs
- [ ] Begin replacing stubs from the inside out (innermost first, or riskiest first)
- [ ] Keep integration tests green throughout

---

## Example: Dashboard Connected to a Stub API

**Scenario**: HTML dashboard prototype needs live data from an API that doesn't exist yet.

**Step 1 — Define the contract:**
```json
// GET /api/v1/metrics — agreed response shape
{
  "revenue": { "current": 142000, "delta": 0.12 },
  "activeUsers": 3821,
  "conversionRate": 0.034,
  "updatedAt": "2026-04-07T09:00:00Z"
}
```

**Step 2 — Create the stub endpoint:**
```python
# api/routes/metrics.py
# STUB: Returns hardcoded data. Replace with MetricsService.get_summary() when ready.
@router.get("/api/v1/metrics")
async def get_metrics():
    return {
        "revenue": {"current": 142000, "delta": 0.12},
        "activeUsers": 3821,
        "conversionRate": 0.034,
        "updatedAt": datetime.utcnow().isoformat() + "Z"
    }
```

**Step 3 — Wire the dashboard:**
```javascript
// dashboard.js — fetches from real endpoint (stub for now)
async function loadMetrics() {
  const res = await fetch('/api/v1/metrics');
  const data = await res.json();
  document.getElementById('revenue').textContent = formatCurrency(data.revenue.current);
  document.getElementById('active-users').textContent = data.activeUsers.toLocaleString();
}
```

**Result**: Dashboard renders real data, API is reachable, end-to-end flow is validated — before the MetricsService or database exist.