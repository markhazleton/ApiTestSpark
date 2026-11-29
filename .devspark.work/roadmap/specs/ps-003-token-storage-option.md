---
id: ps-003
title: Choose where acquired tokens are stored (Local, Session, Memory)
status: proposed
order: 30
depends_on: []
blockers: []
delivery: []
---

# ps-003: Choose where acquired tokens are stored (Local, Session, Memory)

## Outcome

A host can set `TokenStorage` to Local (today's default), Session or Memory; the SPA's persist middleware follows it and a Clear tokens control exists. Closes the *Token handling* gap before user tokens and refresh tokens arrive. (GitHub #14.)

## Current Reality

`src/store/authStore.ts` persists acquired access tokens to `localStorage` per environment (FR-015 deliberately reversed earlier session-only behavior). Configuration reaches the SPA through `/api-test-spark/config`.

## Scope and Independence

In: new option surfaced via `/api-test-spark/config`, per-storage persist behavior, Clear tokens control, README trade-offs. Out: shared session token and sign-in tokens (ps-004, ps-006), which must later honor this option. Stands alone and is useful for existing OAuth tokens.

## Future Health

Adds public API (`ApiTestSparkOptions`), so a minor semver bump and `PublicAPI.Shipped.txt` update. Constitution principles 5 (one concern per store) and 8 (no PII/PHI in stores, logs or test data) apply.

## Dependencies and Decisions

None. ps-004 and ps-006 should respect it. Source: GitHub #14.

## Completion Expectations

Session survives reload but not tab close; Memory does not survive reload; Local unchanged.
