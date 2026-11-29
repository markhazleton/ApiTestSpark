---
id: ps-012
title: Command-line scenario runner for CI
status: proposed
order: 120
depends_on: [ps-011, ps-013]
blockers: []
delivery: []
---

# ps-012: Command-line scenario runner for CI

## Outcome

A .NET tool runs exported Arazzo scenarios against a base URL, exits non-zero on failure, writes JUnit XML and JSON, refuses non-allowed hosts by default and reads secrets from the environment. Closes the *CI validation* gap. (GitHub #23.)

## Current Reality

No CLI project exists; the repo ships one NuGet package (`ApiTestSpark`).

## Scope and Independence

In: tool package, `run` command, `--base-url`, `--openapi`, `--var`, `--var-env`, `--report junit:`, host guard, GitHub Actions example. Out: a browser UI. Depends on an engine decision.

## Future Health

Adds a second distributable, so `pack.ps1`, release and semver workflow change. The SPA has no JS test runner by constitution principle 7, which matters if the engine is shared as TypeScript.

## Dependencies and Decisions

Requires ps-011 (scenario semantics) and ps-013 (Arazzo files are the CLI's input). Uncertainty: the issue says same engine as the SPA, but the SPA engine is TypeScript and the tool is .NET (port, embedded runtime, or a shared spec with two implementations). Source: GitHub #23.

## Completion Expectations

Exported scenario exits 0/1 matching browser results; JUnit report written; non-allowed hosts refused.
