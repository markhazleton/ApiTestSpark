---
id: ps-001
title: Harness routes hidden from the host's OpenAPI document
status: complete
order: 10
depends_on: []
blockers: []
delivery: ["PR #29", "merge 354a156"]
---

# ps-001: Harness routes hidden from the host's OpenAPI document

## Outcome

A host using `AddOpenApi()` + `MapApiTestSpark()` serves an OpenAPI document with no `/api-test-spark` paths in any environment, so generated clients, Scalar/Swagger and committed contracts no longer depend on the build environment. Closes the Vision Delta gap *Host contract hygiene* (bug). (GitHub #12.)

## Current Reality

`ApiTestSparkExtensions.cs` maps the config, remote-spec and remote-call routes with plain `MapGet`/`MapMethods` (lines 253, 314, 400) and never calls `ExcludeFromDescription()`; hosts must filter with `OpenApiOptions.ShouldInclude` themselves.

## Scope and Independence

In: every route `MapApiTestSpark` maps that reaches the API explorer; an `ApiTestSpark.Tests` test that fetches `/openapi/v1.json` and asserts no `/api-test-spark` path; README note that host-side filtering is no longer needed. Out: any other behavior change. Stands alone: a patch release.

## Future Health

Keeps the public API unchanged (`PublicAPI.Shipped.txt` should need no edit). Leaves the integration-test project with its first OpenAPI-document assertion.

## Dependencies and Decisions

None. Source: GitHub #12 (tracked in #24).

## Completion Expectations

Test passes in Development and non-Development. Teaches whether any asset/fallback route also leaks, which informs ps-002.
