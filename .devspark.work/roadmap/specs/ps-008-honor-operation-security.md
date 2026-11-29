---
id: ps-008
title: Honor per-operation OpenAPI security requirements
status: proposed
order: 80
depends_on: []
blockers: []
delivery: []
---

# ps-008: Honor per-operation OpenAPI security requirements

## Outcome

Secured operations show a lock, the token is attached only to them, and sending without a token warns. Closes the *Contract awareness* gap for security. (GitHub #19.)

## Current Reality

`src/` has no references to `securitySchemes` or `security`; the token field appears on every endpoint and is sent wherever filled.

## Scope and Independence

In: parse `securitySchemes`, operation and document-level `security`, lock icons, token field and attachment only where required, pre-send warning, Bearer and header apiKey with graceful fallback for other schemes. Out: OAuth flows beyond what exists. Stands alone.

## Future Health

Should respect `options.AuthScheme` as an override or check. Improves safety (public endpoints never receive the token).

## Dependencies and Decisions

None. Pairs naturally with ps-004. Source: GitHub #19.

## Completion Expectations

Locks appear only on secured operations; public endpoints never get the token.
