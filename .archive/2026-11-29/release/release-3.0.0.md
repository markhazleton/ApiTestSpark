# Release 3.0.0 (2026-11-29)

Window: v2.1.0..HEAD. Version: MAJOR (default environment gating is breaking).

## Delivered
- Harness routes hidden from the host OpenAPI document (PR #29).
- Harness active only in Development by default; new `AllowAllEnvironments` option; Production startup warning (PR #30).
- npm and NuGet dependencies at the latest safe versions within current majors (PR #31).

## Archived (manifest: archive-manifest-3.0.0.json)
- pr-review: pr-29, pr-30, pr-31
- roadmap specs: ps-001, ps-002, ps-014

## Gates
- `pack.ps1`: audit, lint, build, pack pass; ApiTestSpark.3.0.0.nupkg 0.51 MB
- `dotnet test ApiTestSpark.Tests`: 61 passed; `dotnet build SampleApi`: 0 warnings
- `release-archive validate`: OK; Knowledge builds

## Left for decision
- Pre-existing planning identifiers (`FR-###`, `T0xx`) in `src/` and `HarnessIntegrationTests.cs`: not removed.
