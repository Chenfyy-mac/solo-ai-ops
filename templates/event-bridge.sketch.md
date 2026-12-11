# Event bridge sketch (pattern only)

This is a design sketch, not production code. Implement in your own stack.

## Goal

When a worker thread finishes (or stalls), emit a completion event. A small bridge
delivers that event to the owning supervisor bot, which re-reads real state and
writes a short report. Nobody polls every few minutes.

## Pieces

1. **Producer** — the execution runtime (or a thin wait wrapper) writes a JSON
   event: `{ event_id, task_id, owner_bot, status, evidence_path, ts }`.
2. **Bus / ledger** — append-only local ledger + optional fan-out to a Worker.
3. **Delivery** — signed webhook or peer messaging to the owning bot.
4. **Consumer** — owning bot wakes, de-dupes by `event_id`, verifies artifacts,
   then reports. Quiet if nothing changed.

## Hard rules

- Secrets stay in env / secret store, never in the event body beyond opaque IDs.
- Delivery failure must be visible (ledger status), with a one-shot timeout fallback.
- `status=completed` + `exit 0` still requires evidence check before "passed".
- One owner per task; do not wake a different bot's channel with the same key.

## Minimal event shape

```json
{
  "event_id": "<uuid>",
  "task_id": "<owner-local-id>",
  "owner_bot": "<bot-id-or-name>",
  "status": "completed|failed|timeout|needs_input",
  "evidence_path": "%WORK%/results/<task_id>/",
  "ts": "2026-12-11T10:00:00+08:00"
}
```
