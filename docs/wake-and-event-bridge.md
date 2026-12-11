# Wake and event bridge

## Problem

Polling a thread every few minutes burns tokens and still misses quiet waits.
A lead that delegated work and sits in `waiting` with `pendingRequestCount=0`
is often healthy — not stuck.

## Pattern

1. After dispatch, attach **one** shared waiter per run (same `task_id` + result dir).
2. On terminal state, the waiter writes a local status file and notifies the owning bot.
3. Add a **one-shot timeout fallback** that only fires if the waiter never marked done.
4. The owning bot re-reads real artifacts, then short-reports (or stays quiet).
5. Optional: a small Cloudflare (or similar) Worker relays peer messages so Grok Bot can wake Dot without the human checking in.

See `templates/event-bridge.sketch.md` for a minimal event shape.

## Needs-input

- Only `pendingRequestCount > 0` is a real ask-back.
- Answer from context when safe; escalate product trade-offs and missing business facts to the user; then fill the answer back into the same thread.
- Some backends emit `NEEDS_BOT_INPUT` and exit — treat as terminal, refill, re-attach waiter; do not short-report "done".

## Quiet patrol

A weekday read-only governance patrol (~09:30 local) checks authorized drift.
No new risk / blocker / decision → stay silent.
