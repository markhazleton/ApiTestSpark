---
id: ps-011
title: Saved scenarios with assertions
status: proposed
order: 110
depends_on: [ps-004, ps-005]
blockers: []
delivery: []
---

# ps-011: Saved scenarios with assertions

## Outcome

Ordered steps with captures and assertions run in the browser to per-step PASS/FAIL, and a Doc Builder capture converts into a scenario. Closes the *Repeatable validation* gap for authoring and running; file interchange is ps-013. (GitHub #22.)

## Current Reality

The Doc Builder captures live calls but cannot replay or assert; no scenario concept exists.

## Scope and Independence

In: scenario model, runner (stop or continue on failure), per-step and per-assertion status, JSONPath, header and response-time assertions, browser-local storage, Doc Builder conversion, reference sign-up scenario in `SampleApi`. Out: Arazzo import/export (ps-013) and the CLI (ps-012). Stands alone: scenarios are useful in the browser without any file format.

## Future Health

Keep the scenario model and run semantics separable from the UI so ps-013 can map them to Arazzo and ps-012 can reuse them (see ps-012 uncertainty). Reuse the runtime-expression evaluator from ps-010 rather than writing a second one.

## Dependencies and Decisions

Requires ps-004 and ps-005; shares expression evaluation with ps-010. Split from the original combined PS on developer approval. Source: GitHub #22.

## Completion Expectations

A five-step scenario with captures and assertions runs to per-step PASS/FAIL, and a Doc Builder session converts into a scenario. Teaches whether the scenario model maps cleanly to Arazzo before ps-013 commits to it.
