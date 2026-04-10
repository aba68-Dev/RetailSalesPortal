# TSI Collections 5.0 - Architecture Executive Summary

## What the system is

`TSI Collections` is a layered, client-server web platform with a separated UI and service API:

- `tsi.collections.web` (presentation/UI)
- `tsi.collections.services` (API/business/data orchestration)
- `tsi.collections.resources` (shared models/resources)
- SQL Server persistence (`PaymentData`)
- LDAP/AD integration path

This is a standard **N-tier architecture** using an **MVC + API split**.

## Key architectural patterns in use

- **Layered architecture:** presentation, service, and data responsibilities are separated.
- **MVC pattern:** web app organizes presentation concerns through controllers/views.
- **Adapter pattern (legacy integration):** legacy connectors normalize external system differences.
- **Dependency Injection + Options (5.0):** modern ASP.NET Core composition and typed configuration.

## What is working well

- Clear separation between web and service projects.
- Technology choices are maintainable and familiar for .NET teams.
- Existing architecture can evolve incrementally without full rewrite.

## Main risks to address

- Sensitive configuration/secret exposure must be fully eliminated.
- API contracts and error handling need stronger standardization.
- Business logic boundaries should be clarified to prevent controller bloat.
- Observability and automated tests need to be strengthened for safer releases.
- Security model needs explicit end-to-end definition (authN/authZ policies).

## Priority actions (next 90 days)

1. **Secure config and secrets**
   - Move secrets out of source, rotate credentials, validate config at startup.
2. **Stabilize API behavior**
   - Version routes, formalize DTO contracts, centralize exception handling.
3. **Improve maintainability**
   - Introduce application service layer and keep controllers thin.
4. **Harden operations**
   - Add correlation IDs, health checks, and stronger integration test coverage.

## Executive decision guidance

- **Recommended strategy:** modernize `5.0` incrementally while containing `4.5/2.0` as legacy.
- **Avoid:** large-bang rewrites that increase delivery and operational risk.
- **Governance:** treat architecture/security backlog as a tracked delivery stream, reviewed each sprint.

## Success indicators

- No sensitive secrets in repository.
- Predictable API contracts and standardized error responses.
- Reduced incident triage time via structured observability.
- Higher release confidence from automated integration/smoke tests.

