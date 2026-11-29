# Roadmap: API Test Spark

## Vision

[Vision](vision.md): an embedded, contract-driven test harness that lets a .NET API developer try,
understand and verify their API, and the APIs they consume, from inside the application. It is safe by
default, dependency-free and quick in the inner loop, and a flow built in the browser can run in CI.
Source issues are tracked in [#24](https://github.com/markhazleton/ApiTestSpark/issues/24).

## Current Reality

Evidence from v2.1.0 (`package.json`, `ApiTestSpark/`, `src/`):

| Capability | State | Evidence |
| --- | --- | --- |
| Harness hidden from the host's OpenAPI document | **Verified** | `ExcludeFromDescription()` on the config, remote-spec and remote-call routes; OpenAPI-document test in `ApiTestSpark.Tests` (merged in PR #29, unreleased) |
| Safe default environments | **Verified** | Empty `Environments` means Development only; `AllowAllEnvironments` opts in; Production startup warning; tests in `ApiTestSpark.Tests` (merged in PR #30, unreleased, MAJOR) |
| Token storage choice | **Missing** | `authStore.ts` always persists to `localStorage` |
| Shared host-API token | **Missing** | `EndpointTester.tsx:111` local state; `HostApiScreen.tsx:133` remounts per endpoint |
| Response variables, mailbox, scenarios, Arazzo | **Missing** | No references in `src/` |
| OpenAPI `security`, `links`, problem details, `Retry-After` | **Missing** | No references in `src/` |
| OAuth `client_credentials` and header-token expansion | **Verified** | `authStore`, `RemoteApiProfileOAuth`, existing OAuth tests in `ApiTestSpark.Tests` |
| CLI runner | **Missing** | Only one NuGet package exists |
| Dependency currency | **Partial** | 0 known vulnerabilities (`npm audit`, `dotnet list package --vulnerable`), but 23 npm and 3 NuGet packages are behind within their current major; three major jumps (TypeScript 7, .NET 11 line, `Microsoft.OpenApi` 3) are available and deliberately not taken |

## Vision Delta

| Area | Classification | Gap | Increment |
| ---- | -------------- | --- | --------- |
| Host contract hygiene | Keep | Closed by ps-001 (merged, unreleased) | [ps-001](../../.archive/2026-11-29/roadmap/specs/complete/ps-001-exclude-harness-routes-from-openapi.md) |
| Safe defaults | Keep | Closed by ps-002 (merged, unreleased); the live demo opts in with `AllowAllEnvironments` | [ps-002](../../.archive/2026-11-29/roadmap/specs/complete/ps-002-secure-by-default-environments.md) |
| Token handling | Add | No control over where tokens persist (ps-004 and ps-006 depend on it) | [ps-003](specs/ps-003-token-storage-option.md) |
| Authenticated flows | Add | Token re-pasted per endpoint; no sign-in or refresh | [ps-004](specs/ps-004-shared-session-token.md), [ps-006](specs/ps-006-signin-flow-with-refresh.md) |
| Multi-step workflows | Add | No way to carry values between calls | [ps-005](specs/ps-005-response-variables.md) |
| Email-driven flows | Add | No view of Development mailbox | [ps-007](specs/ps-007-dev-mailbox-inbox-panel.md) |
| Contract awareness | Add | Security requirements and links ignored | [ps-008](specs/ps-008-honor-operation-security.md), [ps-010](specs/ps-010-openapi-links-next-steps.md) |
| Error comprehension | Improve | Problem details and Retry-After not understood | [ps-009](specs/ps-009-problem-details-and-retry-after.md) |
| Repeatable validation | Add | No saved scenarios or assertions; no portable file format | [ps-011](specs/ps-011-saved-scenarios.md), [ps-013](specs/ps-013-arazzo-import-export.md) |
| CI validation | Add | No command-line runner | [ps-012](specs/ps-012-cli-scenario-runner.md) |
| Dependency currency | Keep | Closed by ps-014 (merged, unreleased): npm and NuGet packages at their latest safe releases within the current majors; updates remain manual (no Dependabot) | [ps-014](../../.archive/2026-11-29/roadmap/specs/complete/ps-014-dependencies-at-latest-safe-versions.md) |
| Remote API parity | Investigate | The Vision treats remote APIs as equals to the host. ps-004 keeps per-profile tokens, but ps-006 (sign-in), ps-007 (mailbox), ps-008 to ps-010 and ps-011 are specified for the host only | None yet; see Open Decisions |

## Strategy

**Evolve the current architecture; no replacement.** The SPA's layered structure, Zustand stores and
`useMutation` hooks already fit every item. Direction by area:

- **Safe defaults first.** ps-001 to ps-003 are small, independent and harden what ships today before
  new capability widens the surface (tokens, refresh tokens, mailbox). ps-014 refreshes dependencies to the
  latest safe versions on the same principle, ahead of the token and refresh work.
- **Build the authenticated-flow foundation in two small steps** (shared token, then variables) rather
  than one large "workflow" feature, so each ships alone.
- **Read more of the OpenAPI contract** (ps-008 to ps-010) independently of the workflow chain.
- **Repeatable validation last**, once the token and variable foundations are proven.

Alternatives considered: a single "workflows" PS (rejected: bundles independently shippable outcomes);
a custom scenario format (rejected in the issue in favor of Arazzo for interoperability).

## Experiments and Uncertainties

| Uncertainty | Smallest experiment | Affects |
| --- | --- | --- |
| Can scenario semantics be shared between the TypeScript SPA and a .NET CLI? | Spike: run one Arazzo file through a minimal .NET runner and compare results with the SPA (after ps-011 settles the model) | [ps-012](specs/ps-012-cli-scenario-runner.md), [ps-013](specs/ps-013-arazzo-import-export.md) |
| Should captured secrets share the token-storage setting? | Decide when ps-003 and ps-005 are specified | [ps-003](specs/ps-003-token-storage-option.md), [ps-005](specs/ps-005-response-variables.md) |

## Journey

- **Near term (suggested v2.2):** [ps-001](../../.archive/2026-11-29/roadmap/specs/complete/ps-001-exclude-harness-routes-from-openapi.md), [ps-002](../../.archive/2026-11-29/roadmap/specs/complete/ps-002-secure-by-default-environments.md), [ps-014](../../.archive/2026-11-29/roadmap/specs/complete/ps-014-dependencies-at-latest-safe-versions.md), [ps-003](specs/ps-003-token-storage-option.md),
  [ps-004](specs/ps-004-shared-session-token.md), [ps-005](specs/ps-005-response-variables.md). Mostly SPA work with small server-side changes; only ps-002
  is behavior-breaking. Deliver ps-003 before ps-004 so user tokens are never persisted without a storage choice.
- **Medium term:** [ps-006](specs/ps-006-signin-flow-with-refresh.md) (sign-in and refresh), [ps-007](specs/ps-007-dev-mailbox-inbox-panel.md) (mailbox inbox),
  [ps-008](specs/ps-008-honor-operation-security.md) (security requirements), [ps-009](specs/ps-009-problem-details-and-retry-after.md) (problem details),
  [ps-010](specs/ps-010-openapi-links-next-steps.md) (links). Dependencies: ps-004 needs ps-003; ps-006 needs ps-004; ps-007 needs ps-005. ps-007 is the narrowest item (it needs a host-side mailbox convention); defer it first if scope must shrink.
- **Long term:** [ps-011](specs/ps-011-saved-scenarios.md) (scenarios in the browser), [ps-013](specs/ps-013-arazzo-import-export.md) (Arazzo import and export)
  and [ps-012](specs/ps-012-cli-scenario-runner.md) (CLI runner), the last gated on the shared-engine experiment above.

ps-001, ps-002 and ps-014 are complete (merged, not yet released). All other items are `proposed`; none is marked `ready` until its boundary is accepted.

## Open Decisions

- Remote API parity: for each of ps-006 to ps-011 and ps-013, decide whether remote profiles are in the same PS, a follow-on PS, or out of scope. Depends on how the server-side proxy can safely carry sign-in and mailbox flows.
- Adoption target: the Vision's adoption criterion is directional; name a measure if one is wanted.
- ps-012: engine approach (port, embedded runtime, or shared spec).

## Decisions

- ps-002 delivered as a direct default change (no deprecation release), versioned MAJOR, with a named `AllowAllEnvironments` opt-in. Basis: the old default exposed the remote-call proxy in Production, and the developer chose the breaking change with a CHANGELOG migration note over a warning period. Whether hosts relied on the old default is not yet known; watch release feedback.

- Vision confirmed by the developer. Primary user: the daily .NET API developer. Supported in Development and shared test environments, with the public demo as a deliberate exception. Excludes a Postman-style product and a hosted service. Scenarios are for smoke and contract checks. Remote APIs are equal first-class. Attributes in priority order: safe by default, contract-driven, zero-dependency and tiny, fast inner loop.
- Roadmap consolidation review, developer-approved: keep the other PSs separate (merging would bundle independently shippable outcomes); sequence ps-003 before ps-004 (ps-004 now depends on ps-003) so user tokens are never persisted without a storage choice; split the original ps-011 into ps-011 (author and run scenarios) and ps-013 (Arazzo import and export), with ps-012 depending on both; share one runtime-expression evaluator between ps-010 and ps-011; ps-007 stays but is the first candidate to defer.
- Source of items: the open GitHub issues #12 to #23 (tracking issue #24). Issues #4 and #5 are closed and are not roadmapped.

## Delivered

- [ps-001-exclude-harness-routes-from-openapi](../../.archive/2026-11-29/roadmap/specs/complete/ps-001-exclude-harness-routes-from-openapi.md) — complete; archived with release 3.0.0
- [ps-002-secure-by-default-environments](../../.archive/2026-11-29/roadmap/specs/complete/ps-002-secure-by-default-environments.md) — complete; archived with release 3.0.0
- [ps-014-dependencies-at-latest-safe-versions](../../.archive/2026-11-29/roadmap/specs/complete/ps-014-dependencies-at-latest-safe-versions.md) — complete; archived with release 3.0.0
