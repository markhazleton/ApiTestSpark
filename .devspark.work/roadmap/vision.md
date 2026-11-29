# Vision: API Test Spark

## Product Purpose

An API developer should be able to try, understand and verify their API from inside the application
itself, with no separate tooling or deployment. One line, `MapApiTestSpark()`, embeds a test harness
that reads the API's own OpenAPI contract.

## Target Users and Outcomes

The primary user is the .NET API developer working daily in the inner loop. They can explore any
endpoint, sign in once, chain calls without copy and paste, and turn a working flow into a check that
runs again in CI. Developers consuming other APIs get the same experience against remote APIs.

## Defining Attributes

When these conflict, they win in this order:

1. **Safe by default.** Conservative out of the box. Riskier capabilities, such as the remote proxy and
   running outside Development, are explicit opt-ins.
2. **Contract-driven.** The OpenAPI document is the source of truth for endpoints, security, links and
   examples, so the harness needs little configuration.
3. **Zero-dependency and tiny.** No package dependencies, a small embedded footprint, and no `wwwroot`
   or Swagger dependency.
4. **Fast inner loop.** Trying an endpoint and seeing the request and response is quick.

## Essential Capabilities

- Explore and call the host API and remote OpenAPI-described APIs as equals.
- Run authenticated multi-step flows: a shared token, sign-in and refresh, captured variables, and a
  development mailbox.
- Understand the contract and its errors: security requirements, links, problem details.
- Capture live calls into documentation.
- Run repeatable smoke and contract scenarios, in the browser and in CI.

## Explicit Exclusions

- Not a Postman or Insomnia replacement: no collections, cloud sync, accounts or team workspaces.
- Not a hosted service: it always ships inside the host application.
- Scenarios are for smoke and contract checks, not a substitute for a team's own test suites.

## Success Criteria

- A typical .NET 10 minimal API is working in minutes with no host-side workarounds.
- A tester can complete sign-up, confirmation, sign-in, secured calls and refresh without copying
  values by hand.
- A flow built in the browser runs unchanged in CI and fails the build on a regression.
- Adoption grows (NuGet downloads, GitHub activity, third-party usage), with the public demo as a
  credible showcase.

## Nonnegotiable Constraints

- It ships embedded in the host application through one call.
- It holds no PII/PHI and redacts secrets in debug output.
- The public demo at apitest.makeboldspark.com keeps working, so safe defaults must still allow a
  deliberate public-demo configuration.
