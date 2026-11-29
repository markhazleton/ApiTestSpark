---
id: ps-004
title: One shared Bearer token for the host API
status: proposed
order: 40
depends_on: [ps-003]
blockers: []
delivery: []
---

# ps-004: One shared Bearer token for the host API

## Outcome

The host API's token is set once and sent from every endpoint tester, per remote profile, with JWT `exp` countdown and an expired badge. Closes the *Authenticated flows* gap at its smallest step. (GitHub #15.)

## Current Reality

`EndpointTester.tsx:111` holds the token in local `useState('')` and `HostApiScreen.tsx:133` remounts the tester per endpoint, so the token is re-pasted and lost on every switch.

## Scope and Independence

In: a token store following the `authStore` Zustand pattern, explorer-header field with clear, JWT expiry display, separate tokens per remote profile. The token store honors the `TokenStorage` choice delivered by ps-003, so user tokens are never persisted to `localStorage` without an opt-in path. Out: obtaining the token (ps-006). Stands alone once ps-003 has delivered.

## Future Health

New store joins the `src/store/index.ts` barrel. Constitution principles 5 (one concern per store) and 8 (no PII/PHI in stores, logs or test data) apply. Must not close off ps-006 reusing the same store.

## Dependencies and Decisions

Requires ps-003 (decided: sequencing it first keeps the Vision's safe-by-default attribute; the alternative was a Session/Memory default here). Related: ps-006. Source: GitHub #15.

## Completion Expectations

Set once, call several secured endpoints with the header; switching never clears it; opaque tokens work without expiry. Teaches the store shape ps-006 and ps-011 will reuse.
