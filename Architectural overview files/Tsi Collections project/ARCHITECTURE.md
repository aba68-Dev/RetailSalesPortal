# TSI Collections 5.0 Architecture and Security Reference

## Purpose

This document defines the current architecture style, architecture pattern, and design patterns used in this repository, with focus on the `Development/5.0` solution. It also captures security observations and a prioritized modernization backlog.

---

## 1) Architecture Definition

- **Architecture style:** Layered (N-tier) client-server
- **Architecture pattern:** MVC + Service API split
- **Primary design patterns in code:**
  - Adapter (legacy integration layer)
  - Factory Method (reflection-based object creation in legacy layer)
  - Dependency Injection + Options pattern (ASP.NET Core 5.0 apps)

### How this maps to the solution

- `tsi.collections.web`: Presentation/UI container (ASP.NET Core MVC)
- `tsi.collections.services`: API and business/data orchestration container
- `tsi.collections.resources`: Shared model/resource/config library
- SQL Server (`PaymentData`): Persistence
- LDAP/AD integration via service helper

---

## 2) Current-State Landscape (Repository-level)

This repository contains multiple tracks:

- `Development/5.0`: Primary/current architecture
- `Development/4.5`: Legacy MVC + Web API track
- `Development/2.0`: Legacy ASMX/SOAP + adapter-heavy integration

The architecture statements in this document are anchored on `5.0`, while `4.5` and `2.0` are treated as legacy contexts that inform pattern history and migration decisions.

---

## 3) C4 Level 2 (Container View) - 5.0

```mermaid
flowchart LR
    Client[Browser] -->|HTTPS| Web[tsi.collections.web ASP.NET Core MVC]
    Web -->|REST/JSON| Api[tsi.collections.services ASP.NET Core API]
    Api -->|EF Core| Sql[(PaymentData SQL Server)]
    Api -->|LDAP| Ad[(Active Directory / LDAP)]
    Web --> Res[tsi.collections.resources]

    subgraph Config
      WebCfg[web appsettings.json]
      ApiCfg[services appsettings.json]
      Sec[Secrets / env vars]
    end

    WebCfg --> Web
    ApiCfg --> Api
    Sec --> Web
    Sec --> Api
```

### Container responsibilities

- **Web (`tsi.collections.web`)**
  - MVC routing and view composition
  - Calls service API for business/data operations
  - Uses shared resource models/config objects

- **Services (`tsi.collections.services`)**
  - API endpoint boundary
  - Data orchestration with EF Core `PaymentDataContext`
  - LDAP integration helper path

- **Resources (`tsi.collections.resources`)**
  - Shared models/settings across web and services

- **SQL Server**
  - Stores users, accounts, system metadata, prompt mappings

- **LDAP/AD**
  - Directory lookup/integration path

---

## 4) C4 Level 3 (Component View) - `tsi.collections.services`

### Components

- **API Entry (Controllers)**
  - HTTP request boundary, model binding, response shaping

- **Application Composition (`Startup`)**
  - Registers MVC, options/config, DB context, middleware pipeline

- **Persistence (`PaymentDataContext`)**
  - EF Core unit-of-work boundary and entity mappings

- **Domain/Data Models (`models/*`)**
  - Entity/data structures for persistence and configuration

- **Integration (`helpers/LDAPConnect`)**
  - LDAP/AD access helper abstraction point

- **Logging**
  - Framework logging providers configured at startup

### Internal flow

1. Request enters controller.
2. Controller validates input and invokes data/integration logic.
3. `PaymentDataContext` performs DB read/write as needed.
4. Optional LDAP helper call is performed.
5. Response returned with status and payload.

---

## 5) Design Pattern Notes

## 5.1 Adapter (clear in legacy 2.0)

- `baseAdapter` defines operation contract.
- `crsAdapter` maps system-specific external service calls to that contract.
- This isolates integration-specific details from caller behavior.

## 5.2 Factory Method (legacy 2.0)

- `dcController.createBusinessObject()` constructs adapter from configured type at runtime.
- Reflection (`Activator.CreateInstance`) enables pluggable adapter implementation.

## 5.3 Dependency Injection + Options (5.0)

- `Startup.ConfigureServices(...)` registers framework/data services.
- Controllers consume typed configuration via `IOptions<AppSettings>`.

---

## 6) Security Analysis Summary

## Included in current analysis

- Configuration and secret handling risk
- API contract hardening and data minimization
- LDAP integration resilience/error handling
- Standardized error responses and operational traceability

## Not yet fully implemented as a dedicated program

- End-to-end authentication/authorization design
- Centralized policy model (RBAC/claims)
- Full security testing pipeline (SAST/DAST/dependency governance)
- Formal data protection model (PII, retention, audit depth)

---

## 7) Gap Analysis (Current vs Target)

- **Thin API surface today:** endpoint layer appears scaffold/minimal in `5.0` services.
- **Business logic layering risk:** controllers may become transaction-script heavy.
- **Data boundary maturity:** direct EF usage is fine, but complex operations need explicit abstraction and transaction rules.
- **Secret hygiene:** sensitive values should be fully externalized.
- **Consistency gaps:** validation and error shape should be centralized.
- **Observability maturity:** structured logs, correlation IDs, and health checks should be standardized.
- **Testability:** stronger unit/integration coverage needed around service workflows and external dependencies.

---

## 8) Prioritized Backlog

## Epic A - Security and configuration hardening

- **A1 (L):** remove and rotate secrets from source, adopt secret store/env strategy
- **A2 (M):** validate required config at startup (fail fast)
- **A3 (S/M):** define authN/authZ/CORS model for API surface

## Epic B - API contract stability

- **B1 (M):** versioned route conventions (`/api/v1/...`)
- **B2 (M/L):** explicit request/response DTOs by feature
- **B3 (M):** global exception handling + standard problem response

## Epic C - Application layer extraction

- **C1 (L):** introduce application services and thin controllers
- **C2 (M):** organize by feature/bounded context

## Epic D - Data access quality

- **D1 (M/L):** enforce transaction boundaries for multi-step writes
- **D2 (M):** profile and optimize critical queries/indexes
- **D3 (S/M optional):** repository abstractions for complex domains only

## Epic E - LDAP integration hardening

- **E1 (M):** timeout/retry/error policy for LDAP calls
- **E2 (S/M):** interface + fake client for tests

## Epic F - Observability and operations

- **F1 (M):** structured logging with correlation IDs
- **F2 (S/M):** readiness/liveness health checks

## Epic G - Quality gates

- **G1 (L):** API+DB integration test harness in CI
- **G2 (M):** fast smoke suite for key user flows

---

## 9) Recommended Sequence

1. A1 -> A2
2. B3 + F1
3. C1
4. B1 + B2
5. D1 + D2
6. E1 + E2
7. G1 + G2

---

## 10) Ownership and Update Cadence

- Keep this document owned by architecture/tech lead.
- Review every sprint for changes in API contracts, security controls, and modernization status.
- Treat backlog items as living work packages and update size/order based on production telemetry and release pressure.

---

## 11) Architectural Patterns explained
Adapter Pattern was implemented in the legacy 2.0 integration layer, specifically under:

Development/2.0/CollectionsWeb-WS
The Adapter pattern shows up in these roles:

baseAdapter (Development/2.0/CollectionsWeb-WS/baseAdapter.cs)
defines the common contract (abstract operations like getDebtor(), makeCreditCardPayment(), etc.)
crsAdapter (Development/2.0/CollectionsWeb-WS/crsAdapter.cs)
concrete adapter that translates those generic operations into calls to CRSWrapper.CRS (external system API)
dcController (Development/2.0/CollectionsWeb-WS/dcController.cs)
uses createBusinessObject() to instantiate the adapter and call through the abstract interface
So: the Adapter pattern is not primarily in 5.0, it is a strong pattern in the 2.0 CollectionsWeb-WS layer used to isolate the external CRS integration.

Factory Method: also in the legacy 2.0 layer (Development/2.0/CollectionsWeb-WS).

dcController.createBusinessObject() in dcController.cs acts as the factory method.
It reads adapter type from config (Parameters["Adapter"]) and creates it via Activator.CreateInstance(...).
That is runtime selection/creation of a concrete baseAdapter implementation.
Dependency Injection: in the 5.0 apps (modern ASP.NET Core composition root).

Development/5.0/tsi.collections.services/Startup.cs
registers services via ConfigureServices(...), e.g. AddMvc(), AddDbContext<PaymentDataContext>(...), Configure<AppSettings>(...).
Development/5.0/tsi.collections.web/Startup.cs
same DI container pattern for MVC/options.
Constructor injection example:
Development/5.0/tsi.collections.web/controllers/PaymentController.cs
receives IOptions<AppSettings> in constructor.
So in short:

Factory Method -> 2.0 legacy CollectionsWeb-WS
Dependency Injection -> 5.0 tsi.collections.web and tsi.collections.services

---

## 12) Architectural Patterns explained for Folder 4.5

MVC pattern (presentation layer)

In Development/4.5/tsi.collections.web/Controllers/* (HomeController, PaymentController, AccountController, ManageController).
Standard ASP.NET MVC controller/view flow.
Web API Controller pattern (service layer)

In Development/4.5/tsi.collections.services/Controllers/* (AuthenticateController, DataLakeController, Payments/PaymentController, etc.).
Endpoints are organized as controller actions returning IHttpActionResult / HttpResponseMessage.
Layered/N-tier separation

tsi.collections.web (UI) and tsi.collections.services (API/data) are separate projects.
Data access is performed through EF context DataConnect in Development/4.5/tsi.collections.services/Models/DataConnect.Context.cs.
Template Method (base-controller hook style)

Development/4.5/tsi.collections.web/Controllers/BaseController.cs overrides OnActionExecuted(...) to apply common post-action behavior for derived controllers.
Dependency management via OWIN per-request context (light DI/lifetime pattern)

In Development/4.5/tsi.collections.web/App_Start/Startup.Auth.cs using CreatePerOwinContext(...).
This is not a full modern DI container style like Core, but it does apply inversion/lifetime composition for auth components.
What I don’t see as strong first-class patterns in 4.5 (compared to 2.0):

No clear Adapter/Factory Method implementation like baseAdapter/crsAdapter + runtime factory in 2.0.
No explicit Repository/Unit of Work abstraction beyond EF DbContext usage.
If you want, I can add a dedicated “4.5 pattern map” section into Development/5.0/ARCHITECTURE.md so each version (2.0, 4.5, 5.0) has its own pattern breakdown.
