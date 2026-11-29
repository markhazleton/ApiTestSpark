---
id: ps-009
title: RFC 9457 problem details, field-level errors and Retry-After
status: proposed
order: 90
depends_on: []
blockers: []
delivery: []
---

# ps-009: RFC 9457 problem details, field-level errors and Retry-After

## Outcome

`application/problem+json` renders as a structured card, validation `errors` map to request fields, and 429/503 show a Retry-After countdown. Closes the *Error comprehension* gap. (GitHub #20.)

## Current Reality

`src/utils/errorMessages.ts` shows canned messages; responses appear as generic JSON; `Retry-After` is ignored.

## Scope and Independence

In: problem card with raw JSON still available, case-insensitive field mapping against the request schema, countdown that disables retry. Out: changes to server behavior. Stands alone.

## Future Health

Keep the existing canned message when `Retry-After` is absent. Uses the existing debug-store error categories.

## Dependencies and Decisions

None. Source: GitHub #20.

## Completion Expectations

Problem details render structured; matching fields are highlighted; 429 with the header counts down.
