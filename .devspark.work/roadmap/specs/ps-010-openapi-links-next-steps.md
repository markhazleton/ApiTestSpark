---
id: ps-010
title: OpenAPI Link Objects as Next step actions
status: proposed
order: 100
depends_on: []
blockers: []
delivery: []
---

# ps-010: OpenAPI Link Objects as Next step actions

## Outcome

Responses show Next steps buttons for declared `links`; clicking one opens the target operation pre-filled by evaluating runtime expressions against the response. Closes the *Contract awareness* gap for operation chaining. (GitHub #21.)

## Current Reality

`src/` has no references to `links` or `operationRef`.

## Scope and Independence

In: parse `responses.<code>.links`, runtime-expression evaluation (`$response.body#/…`, `$response.header.…`, `$request.…`), flag unresolvable expressions, an example transformer in `OPENAPI-DOTNET.md`. Out: scenarios. Works without variables; stores values as variables when ps-005 exists.

## Future Health

Expression evaluator should be reusable by ps-011 (and through it ps-013 and ps-012) so the implementations do not diverge.

## Dependencies and Decisions

None (better with ps-005). Source: GitHub #21.

## Completion Expectations

Links resolve into pre-filled requests; unresolved expressions are flagged rather than sent empty.
