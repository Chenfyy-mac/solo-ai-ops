---
name: event-driven-delivery
description: >-
  Clarify goals, think deeply only when risk warrants it, and drive delivery with
  events instead of polling the model.
---
# Event-driven delivery

## Goals first

Write goal, scenario, I/O, scope / non-goals, constraints, acceptance. Separate fact / assumption / suggestion / unknown. Ask only when ambiguity changes the outcome.

## Risk-triggered depth

- Small reversible tasks: check, implement, verify.
- Unclear goal, repeated failure, or irreversible change: chase root cause, blast radius, and a minimal experiment.
- Encode lessons as tests / types / automation before more prose rules.

## Events over polls

Heavy work goes to an authorized CLI/runtime. Local bookkeeping tracks task id, owner, workspace, deps, evidence path, timeout. Wake a model on success that needs judgment, failure, timeout, or a fork — not on every heartbeat.

## Flow

Need → design (if needed) → isolated implement → self-test → independent accept → authorized land.
