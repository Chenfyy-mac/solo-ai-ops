---
name: model-routing
description: >-
  Choose a model seat from a published policy + local role table before launch.
  Never guess model IDs from a skill snapshot.
---
# Model routing

## Before every launch

1. Run your router against the **pinned published policy** and local role table.
2. Fail closed if version / hash mismatch.
3. Apply the owner's current overrides (cheap vs hard vs must-deliver).
4. Pass the returned `modelSelection` into launch. Log a short seat receipt.

## Defaults (adapt to your pool)

- Day-to-day / read-only chores → cheap gateway.
- Hard / architecture → strong reasoning seat.
- Must-deliver implement / accept / long workers → stable delivery seat (avoid chatty gateways that idle-timeout).
- Cross-family review → different family than the implementer.
- Stall: 2–3 idle timeouts → confirm exit → other backend.

## Do not

- Hard-code seats into skills.
- Edit live roles / publications without approval.
- Copy one machine's router paths onto another machine.
