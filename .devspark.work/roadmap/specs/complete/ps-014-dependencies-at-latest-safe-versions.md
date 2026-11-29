---
id: ps-014
title: NuGet and npm dependencies at the latest safe versions
status: complete
order: 25
depends_on: []
blockers: []
delivery: ["PR #31", "merge bd1e09a"]
---

# ps-014: NuGet and npm dependencies at the latest safe versions

## Outcome

Every npm and NuGet dependency in the repository sits at the newest release that is safe to adopt: free of known vulnerabilities, within the package's current major line, and compatible with the net10.0 target and the pinned TypeScript 6 toolchain. The audits stay clean, the four quality gates pass, and the embedded SPA is no larger or slower than before. Closes the Vision Delta gap *Dependency currency* (improve). It protects the *Safe by default* and *Zero-dependency and tiny* attributes: shipped code stays free of known-vulnerable packages.

## Current Reality

Checked with read-only `npm outdated`, `npm audit`, `dotnet list package --outdated` and `--vulnerable` against v2.1.0 plus the merged work:

- **Security:** `npm audit` reports 0 vulnerabilities; `dotnet list package --vulnerable --include-transitive` reports none for `ApiTestSpark`, `ApiTestSpark.Tests` or `SampleApi`. Nothing is urgent, so this is currency, not remediation.
- **npm, behind within the current major (23 packages):** `react` and `react-dom` 19.2.7 to 19.3.1, `vite` 8.0.16 to 8.4.0, `eslint` 10.5.0 to 10.16.0, `typescript-eslint` 8.61.1 to 8.74.0, `@tanstack/react-query` 5.101.0 to 5.108.4, `zustand` 5.0.14 to 5.1.0, `react-router-dom` 7.18.2 to 7.18.7, `tailwindcss` and `@tailwindcss/postcss` 4.3.3 to 4.3.5, `@vitejs/plugin-react` 6.0.2 to 6.3.0, and the Application Insights, `@types/*`, `postcss`, `autoprefixer`, `globals`, `uuid`, `rimraf` and `eslint-plugin-react-refresh` packages.
- **npm major jump offered, not taken:** `typescript` 7.0.2 (Wanted stays 6.0.3). The constitution fixes the toolchain at TypeScript 6 strict.
- **NuGet, behind within net10.0:** `Microsoft.NET.Test.Sdk` 18.10.1 to 18.12.0, `MSTest.TestAdapter` and `MSTest.TestFramework` 4.4.1 to 4.5.3.
- **NuGet major jumps offered, not taken:** `Microsoft.AspNetCore.OpenApi` and `Microsoft.AspNetCore.Mvc.Testing` 10.0.12 to 11.0.0 (a .NET 11 framework line), `Microsoft.SourceLink.GitHub` 10.0.401 to 11.0.100 (build-time only, tied to the same line), and `Microsoft.OpenApi` 2.12.2 to 3.11.1 (the repository deliberately stays on 2.x).
- Dependabot is not configured (`.github/` holds only `copilot-instructions.md` and workflows); updates happen by hand, as in the v2.1.0 audit fixes.

## Scope and Independence

In: bring every npm and NuGet dependency to its newest non-vulnerable release within its current major (and the net10.0 target), refresh the lockfile, and keep `npm audit` and the NuGet vulnerability check clean. Verify with the four quality gates plus a check that the embedded SPA bundle did not grow materially, and note the resulting versions in the CHANGELOG. Where a newer release in the same major breaks lint, the type-check or a test, pin that one package at the last good version and record why rather than widening scope.

Out: the three major-version jumps listed above (each is its own architectural decision), automated update tooling (Dependabot or Renovate), and any behavior change. Stands alone: a patch or minor release with no public API change.

## Future Health

Leaves the project on a current, audited base before ps-003 to ps-006 widen the SPA's surface with token and refresh handling, so later PSs build on supported versions. Keeps the net10.0 target, the TypeScript 6 strict toolchain and the `Microsoft.OpenApi` 2.x line intact, so no credible future option closes. Does not add dependencies; the zero-dependency attribute is preserved.

## Dependencies and Decisions

None blocking. Decisions for the developer when delivery starts: (1) whether the three major jumps become their own PSs now or wait for a reason, with TypeScript 7 and .NET 11 the likely next two; (2) whether to add Dependabot or Renovate as a follow-on so currency does not depend on manual passes (not in this PS).

## Completion Expectations

`npm run lint`, `npm run verify`, `dotnet build ApiTestSpark` and `dotnet test ApiTestSpark.Tests` all pass; `npm audit` and the NuGet vulnerability check report none; `dotnet build SampleApi` stays warning-free. The built SPA's bundle size is compared with the previous build and any material growth is explained. Teaches how often routine updates break the strict TypeScript and lint setup, which informs whether automation is worth adding.
