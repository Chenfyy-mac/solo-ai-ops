---
name: dispatch-and-threads
description: >-
  Open, wait on, and close execution threads under a thin-bot / one-lead model.
  Prefer organize-and-deliver runtime; use execute-and-verify as fallback.
---
# Dispatch and threads

Load `model-routing` before seating. This skill covers launch, wait, ask-back, and closeout — not model IDs.

## Entry

- New work → organize-and-deliver runtime first.
- Fallback to execute-and-verify only when the first runtime cannot take it.
- Running threads stay on their original thread.

## Thin bot

- Open **one** lead with goal, acceptance, background, hard constraints.
- Lead chooses solo / delegate / swarm. Outer bot does not prescribe worker counts.
- No separate top-level accept/repair thread from the outer bot.
- On interrupt/fail: same lead checks the original task id before anything else.

## Wait

- One shared waiter per run; same task id and result directory.
- One-shot timeout fallback that exits quietly if the waiter already marked done.
- `waiting` + `pendingRequestCount=0` after delegate is often healthy — do not spam nudges.

## Closeout

- Re-read real artifacts. `exit 0` ≠ pass.
- Human report: work-item bullets, artifact paths, no internal ids.
- Worktree/branch tip listed in the final reply; unmerged branches get a local archive tag (no push by default).
