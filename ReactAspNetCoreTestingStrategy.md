# Testing strategy for React and ASP.NET Core

Test each behavior at the lowest available layer that can reproduce the failure. Use representative inputs for rules and validations. Add a broader test when it verifies a boundary the focused test does not exercise.

| What to test | Kind of test | Framework | Dependency setup |
| --- | --- | --- | --- |
| Domain rules, calculations, and state transitions | Backend unit | xUnit or NUnit | Call the code directly. Inject in-process fakes for clocks, ID generators, or other collaborators when needed. |
| React logic, form interactions, and component states | Frontend unit or component | Vitest and React Testing Library. Use Vitest Browser Mode when the behavior needs a real browser. | Render with the required providers and fixtures. Use MSW if the component makes HTTP requests. |
| Page behavior on success, slow responses, empty results, and errors | Frontend browser with a stubbed API | Playwright Test, `ui-stubbed` project | Run the real UI. Intercept API calls with Playwright and configure responses per scenario. For example, return `409` and verify the user can correct the order. |
| Routing, request binding, validation, authorization decisions, status codes, and response bodies | In-process API component | LightBDD with xUnit or NUnit and `WebApplicationFactory` | Boot the ASP.NET Core app and call its HTTP endpoints. Replace dependencies through DI as needed. For authorization decisions, use a test authentication handler with explicit claims. |
| API workflows that persist state or call downstream services | API component with dependencies | LightBDD and `WebApplicationFactory`, with Testcontainers, WireMock.Net, or LocalStack as needed | Keep the real application adapters. Point them to a Docker database, a WireMock HTTP endpoint, or LocalStack. Start the dependencies the scenario needs. |
| SQL queries, migrations, constraints, and transactions | Database integration | xUnit or NUnit with Testcontainers for .NET | Run the production database engine and major version in Docker. Apply real migrations, seed the required data, and isolate writes between tests. |
| Outbound HTTP request shape, response parsing, timeouts, and retries | HTTP client integration | xUnit or NUnit with WireMock.Net | Point the real HTTP client at WireMock. Match the request and configure responses, delays, or faults per scenario. Check the requests received when relevant. Run WireMock in a separate container when the API runs in Docker. |
| HTTP requests, response fields, status codes, and event payloads that consumers rely on across independently changing systems | Consumer-driven contract | PactNet for .NET, Pact JS for TypeScript, and Pact Broker for sharing contracts and verification results | Exercise the real consumer client against the Pact mock or use Pact's message support. Verify the resulting contract against the real provider implementation with controlled provider states. Applies to services we own and services another team can verify. |
| Compatibility with a provider that cannot run our contract verification | Provider specification and sandbox compatibility checks | OpenAPI or the published event schema, WireMock.Net for HTTP fixtures, and targeted `HttpClient` checks | Validate local fixtures against the versioned provider specification. Where a sandbox is available, check the interactions we rely on against it. Record the version and the verification scope. |
| AWS adapter operations such as writing an S3 object or sending an SQS message | AWS integration | xUnit or NUnit, LocalStack, and the AWS SDK for .NET | Run LocalStack in Docker and point the real SDK client at it. Provision isolated test resources. Check service and operation coverage. Verify AWS-specific behavior such as IAM permissions in an AWS test account when the release depends on it. |
| Startup, configuration, and network behavior of the packaged API | Out-of-process API component | LightBDD with `HttpClient` and Docker or Testcontainers | Start the API as a separate process or container and call its exposed endpoint. Set dependency endpoints through application configuration. |
| Critical user journeys across the running system | Browser E2E | Playwright Test, `system-e2e` project | Use the deployed UI, real API, and the real dependencies required by the journey. Seed isolated test data and record any substituted dependency. |

## Suite setup

- **Frontend.** Use one Playwright configuration for `ui-stubbed` and `system-e2e`. Share locators and user actions. Reuse an entire spec in both projects when the assertions apply in both and the real-system run verifies an additional boundary.
- **Backend.** Choose the API host and each dependency independently. An in-process API can use a real database in Docker and stubbed downstream HTTP responses from WireMock. Use LightBDD to express API scenarios in business terms.
- **Execution.** Run fast suites and isolated integration tests on pull requests. Run a small E2E smoke suite after deploying a release candidate to the test environment. Include separate-host API or real AWS checks when the change affects those boundaries.

## Contract verification

- **Provider we manage.** Run consumer tests on consumer changes. Run provider verification against the real provider implementation in CI on provider changes and when the consumer contract changes. Use controlled provider data and stub the provider's downstream dependencies as needed.
- **Provider another team manages.** Agree on supported interactions and who runs verification. Publish versioned consumer contracts and have the provider team publish verification results. Use the broker's `can-i-deploy` check when both sides publish the versions and results that apply to the target environment.
- **Provider verification unavailable.** Use the published specification to validate local fixtures and run focused checks against an available provider sandbox. Record which interactions were verified. A green WireMock suite verifies the consumer against configured responses. Provider compatibility needs evidence from the provider or sandbox.

### Frameworks and provider hosting

| Situation | Framework and setup |
| --- | --- |
| .NET consumer or provider | Use **PactNet with xUnit** to write consumer contracts or verify them against an ASP.NET Core provider. |
| React or TypeScript consumer | Use **Pact JS (`@pact-foundation/pact`)** to exercise the API client. Use PactNet to verify the contract when the provider is ASP.NET Core. |
| Provider managed by another team | Use Pact on both sides and share versioned contracts and verification results through **Pact Broker**. |
| Provider-side verification unavailable | Validate WireMock.Net fixtures against the published OpenAPI specification or event schema. Use **xUnit and `HttpClient`** for focused compatibility checks against a provider sandbox when available. |

Use LightBDD for backend API behavior scenarios. For PactNet HTTP provider verification, host the ASP.NET Core app on a real HTTP socket such as Kestrel. The verifier cannot reach the default in-memory `TestServer` used by `WebApplicationFactory`.

## Release evidence

Publish one Allure report per release candidate from suites with compatible adapters. Each CI job uploads its `allure-results` folder, including attachments. Generate the report even if a test job fails, and group results by suite.

Link each QA case to the automated checks that prove its expected results. A single case can draw evidence from multiple layers.

| QA case | Expected result | Automated evidence |
| --- | --- | --- |
| `TC-014` — Reject an order with insufficient stock | The public API returns a stock conflict. | LightBDD API scenario asserts HTTP `409` and the stock error code. |
| `TC-014` | The failed reservation leaves stock unchanged. | Database integration test checks the persisted quantity. |
| `TC-014` | The user sees the error and can correct the quantity. | Playwright test stubs the `409` and verifies the visible response. |

For small projects, the QA release checklist can be three items.

- [ ] Confirm the release candidate is deployed and check the required CI results.
- [ ] Verify changed behavior and bug fixes that lack automated evidence.
- [ ] Smoke-test critical journeys with the real backend and record failures or blocked checks.

## References

- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) and the [test plan matrix](test-plan-matrix.adoc)
- [Vitest Browser Mode](https://vitest.dev/guide/browser/), [Playwright projects](https://playwright.dev/docs/test-projects), and [Playwright API mocking](https://playwright.dev/docs/mock)
- [LightBDD](https://github.com/LightBDD/LightBDD) and [ASP.NET Core integration tests](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
- [WireMock.Net](https://wiremock.org/dotnet/), [Testcontainers for .NET](https://dotnet.testcontainers.org/modules/), and [LocalStack with the AWS SDK for .NET](https://docs.localstack.cloud/aws/connecting/aws-sdks/dotnet/)
- [Contract testing guidelines](ContractTestsGuidlines.md) and [Pact provider verification](https://docs.pact.io/getting_started/verifying_pacts), [PactNet](https://github.com/pact-foundation/pact-net), and [Pact JS](https://docs.pact.io/implementation_guides/javascript/readme)
- [Allure Report generation](https://allurereport.org/docs/v3/generate-report/)
