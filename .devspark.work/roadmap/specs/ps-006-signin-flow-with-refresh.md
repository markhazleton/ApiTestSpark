---
id: ps-006
title: Configurable sign-in by operationId with automatic refresh
status: proposed
order: 60
depends_on: [ps-004]
blockers: []
delivery: []
---

# ps-006: Configurable sign-in by operationId with automatic refresh

## Outcome

A host configures `Login` (operationId, token paths, optional refresh operation) and the SPA offers Sign in/out, refreshes once on 401 or near expiry (rotation-aware) and retries the request. Closes the *Authenticated flows* gap. (GitHub #17.)

## Current Reality

Only OAuth `client_credentials` is supported (`RemoteApiProfileOAuth`); JSON login endpoints require manual token pasting.

## Scope and Independence

In: `LoginFlowOptions` and startup validation of operationIds, Sign in/out controls, single refresh-and-retry, rotating refresh tokens. Out: scenarios. Stands alone once ps-004 has delivered.

## Future Health

New public API: `PublicAPI.Shipped.txt` and semver. Reuses the ps-004 store; honors ps-003 if delivered; uses ps-005 variables when present. Constitution principles 5 (one concern per store) and 8 (no PII/PHI in stores, logs or test data) apply.

## Dependencies and Decisions

Requires ps-004. Source: GitHub #17.

## Completion Expectations

After sign-in, secured calls carry the token; expired tokens refresh once; failed refresh signs out with a clear message.
