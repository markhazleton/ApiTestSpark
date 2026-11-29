---
id: ps-011
title: Saved scenarios with assertions, using Arazzo for import and export
status: proposed
order: 110
depends_on: [ps-004, ps-005]
blockers: []
delivery: []
---

# ps-011: Saved scenarios with assertions, using Arazzo for import and export

## Outcome

Ordered steps with captures and assertions run to per-step PASS/FAIL, convert from a Doc Builder capture, and import/export as Arazzo. Closes the *Repeatable validation* gap. (GitHub #22.)

## Current Reality

The Doc Builder captures live calls but cannot replay or assert; no scenario concept exists.

## Scope and Independence

In: scenario model, runner (stop or continue on failure), status, JSONPath, header and response-time assertions, local storage, Arazzo import/export (`workflows`, `steps`, `operationId`, `parameters`, `requestBody`, `successCriteria`, `outputs`), reference sign-up scenario in `SampleApi`. Out: CLI (ps-012). **Right-sizing watch:** authoring/running and Arazzo interchange are separately shippable; split before delivery if the boundary is too large.

## Future Health

Define the engine so ps-012 can reuse its semantics (see ps-012 uncertainty).

## Dependencies and Decisions

Requires ps-004 and ps-005; shares expression evaluation with ps-010. Source: GitHub #22.

## Completion Expectations

A five-step scenario with captures and assertions runs to per-step PASS/FAIL and round-trips through Arazzo.
