# Dispatch and routing

## Entry preference

1. Prefer the organize-and-deliver runtime (Orca) for new work.
2. Use the execute-and-verify runtime (T3 Code) only as fallback when Orca cannot take the job.
3. Already-running threads keep their original thread — no migrate, no re-dispatch.

## Environment and workspace

- Pick the right environment and project first.
- Prefer an existing purpose-named workspace; create a new named workspace only when none fits.
- Do not drop tasks into a generic default workspace out of habit.
- Thread titles: concise task names, never a sender prefix.

## Thin bot, one lead

- The bot opens **one** lead thread and hands it the goal, acceptance criteria, background, and hard constraints.
- The lead decides how to split work (`delegate_task`, swarm, or solo).
- Do not open a separate top-level acceptance / repair thread from the bot.
- Interrupted / failed / disposed → the same lead checks the original task id first. Status alone does not trigger a new lead.

## Model seating (generic)

- Run a router against a **published policy file** + local role table. Fail closed on version / hash mismatch.
- Do not guess model IDs from a skill snapshot.
- Day-to-day: a cheap company or personal gateway.
- Hard problems: a strong reasoning seat (e.g. GPT Pro class).
- Must-deliver implementation / acceptance / long workers: a stable delivery seat (e.g. Codex class or an intranet gateway) — not a chatty gateway that idle-times out.
- Cross-family review: pick a seat whose family differs from the implementer.
- Stall rule: 2–3 idle timeouts (~12–18 min) with no tool calls → confirm the old worker exited → re-route to another backend.
- Do not change live `roles.json`, PATH, or publication files unless the owner approved that change.

## Parallelism

- Prefer total time-to-accepted delivery over maximizing concurrency.
- Isolate writable dirs and branches per parallel lane.
- Same official baseline + same shared write surface → serialize (or claim a path lease).
- Capacity is observed; do not invent a hard global queue unless you measured the need.

## Mac / other machines

Routing paths and waiters for one workstation must not be copy-pasted onto another machine. Each machine keeps its own role table and wait bridge.
