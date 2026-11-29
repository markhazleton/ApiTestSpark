---
id: ps-005
title: Capture response values as variables and reuse them with {{name}}
status: proposed
order: 50
depends_on: []
blockers: []
delivery: []
---

# ps-005: Capture response values as variables and reuse them with {{name}}

## Outcome

Values captured from responses (JSONPath, optional per-endpoint capture rule) can be referenced as `{{name}}` in path, query, headers, body and token field, with a Variables panel and unresolved-name warnings. Closes the *Multi-step workflows* gap and unblocks ps-007, ps-010 and ps-011. (GitHub #16.)

## Current Reality

No variable mechanism exists; the only placeholders are the fixed header tokens (`{session-guid}`, `{request-guid}`, `{user-*}`).

## Scope and Independence

In: capture UI, `{{}}` substitution extending the existing header-token expansion (no second mechanism), Variables panel (name, value, source, captured-at, edit, delete), scoping per host API and remote profile, substituted values in the debug panel and cURL. Out: scenarios and assertions (ps-011). Stands alone as the manual five-step flow without copy and paste.

## Future Health

One new store with one concern. Constitution principles 5 (one concern per store) and 8 (no PII/PHI in stores, logs or test data) apply. Secrets should respect the token-storage choice and be redactable.

## Dependencies and Decisions

None. Source: GitHub #16. Open question: whether captured secrets share ps-003's storage setting.

## Completion Expectations

The sign-up/confirm/login/refresh flow runs with no copy and paste. Teaches how variables should be scoped before scenarios depend on them.
