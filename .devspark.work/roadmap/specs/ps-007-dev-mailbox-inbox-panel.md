---
id: ps-007
title: Inbox panel for a host's Development mailbox
status: proposed
order: 70
depends_on: [ps-005]
blockers: []
delivery: []
---

# ps-007: Inbox panel for a host's Development mailbox

## Outcome

With `MailboxUrl` set, an Inbox panel lists captured emails with parsed links and a Use values action that fills variables for confirm and reset requests. Closes the *Email-driven flows* gap. (GitHub #18.)

## Current Reality

Nothing in `src/` references a mailbox; the host's mailbox JSON shape is undocumented.

## Scope and Independence

In: `MailboxUrl` option, panel with auto-refresh after each request, link parsing display, Use values into variables, documented JSON shape, Development-only reference mailbox in `SampleApi`. Out: sending mail. No panel and no requests when unset.

## Future Health

New public option. Constitution principles 5 (one concern per store) and 8 (no PII/PHI in stores, logs or test data) apply. Email addresses and tokens are sensitive; test data must stay synthetic.

## Dependencies and Decisions

Requires ps-005 (Use values targets variables). Source: GitHub #18.

## Completion Expectations

Confirm request can reference values filled from the inbox; SampleApi demonstrates it.
