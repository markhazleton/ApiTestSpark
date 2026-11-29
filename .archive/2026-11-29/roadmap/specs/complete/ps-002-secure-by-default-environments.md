---
id: ps-002
title: Harness enabled only in Development unless explicitly opted in
status: complete
order: 20
depends_on: []
blockers: []
delivery: ["PR #30", "merge 23a95cc"]
---

# ps-002: Harness enabled only in Development unless explicitly opted in

## Outcome

`MapApiTestSpark()` with no options is active only in Development; any other environment needs an explicit opt-in, and a startup warning is logged when it is active in Production. Closes the *Safe defaults* gap. (GitHub #13.)

## Current Reality

`ApiTestSparkOptions.Environments` defaults to `[]`, which `ApiTestSparkOptions.cs` (lines 116-119) documents as all environments, so the zero-config quickstart enables the remote-call proxy in Production.

## Scope and Independence

In: new default, explicit opt-in mechanism (`Environments` list and/or a named `AllowAllEnvironments`), startup warning, tests for Production 404 / Development 200, CHANGELOG callout, README Configuration. Out: authentication for the harness. Stands alone.

## Future Health

Behavior-breaking for anyone relying on the old default; changes `ApiTestSparkOptions`, so it needs a `PublicAPI.Shipped.txt` update and a semver decision (`SEMVER: MINOR` with callout, or MAJOR). Open choice: ship directly or warn for one release first.

## Dependencies and Decisions

None. Decision needed: direct change versus one-release deprecation warning. Source: GitHub #13.

## Completion Expectations

Defaults verified in both environments; migration note published. Teaches how many hosts relied on all-environments.
