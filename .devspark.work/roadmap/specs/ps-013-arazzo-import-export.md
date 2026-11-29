---
id: ps-013
title: Arazzo import and export for scenarios
status: proposed
order: 115
depends_on: [ps-011]
blockers: []
delivery: []
---

# ps-013: Arazzo import and export for scenarios

## Outcome

Scenarios can be exported to and imported from Arazzo (`.arazzo.yaml` or `.json`) files, so they can be committed alongside the API and shared with other tools. Closes the *Repeatable validation* gap for interchange and is the input format for ps-012. (Split from GitHub #22.)

## Current Reality

No scenario concept or file format exists today; ps-011 introduces the in-browser model.

## Scope and Independence

In: import and export covering at least `workflows`, `steps`, `operationId`, `parameters`, `requestBody`, `successCriteria` and `outputs`; a documented mapping between the scenario model and Arazzo, including what does not round-trip; the `SampleApi` reference scenario as a committed file. Out: running from the command line (ps-012). Stands alone: after ps-011 has delivered, scenarios stay fully usable in the browser, and this adds portability.

## Future Health

Keep the mapping explicit so ps-012 can read the same files without a second interpretation. Do not bend the in-browser model to fit Arazzo where the specification cannot express an assertion; record the gap instead.

## Dependencies and Decisions

Requires ps-011. Open question: how Arazzo `successCriteria` map to the assertion types ps-011 ships, and whether extension fields are needed for response-time assertions. Source: GitHub #22.

## Completion Expectations

A scenario exported from the browser imports back with the same steps, captures and assertions, and the limits of the mapping are documented. Teaches whether Arazzo is expressive enough before ps-012 depends on it.
