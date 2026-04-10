# MTProjects Architecture Guide

## Scope
This document summarizes the architecture style, architecture patterns, and design patterns used across the `MTProjects` codebase.

The repository is a large .NET Framework solution set with multiple bounded systems (for example `Crisp`, `MyMacquarie`, `Common`, and supporting engines/tools). It combines legacy and modernized components.

## 1) Architecture Style

### Predominant style: Layered modular monolith
At a system level, the repository follows a layered enterprise style:

- **Presentation/API layer**: ASP.NET Web Forms, ASP.NET MVC, and ASP.NET Web API endpoints.
- **Service layer**: WCF service contracts and service hosts.
- **Domain/Application layer**: command/query handlers and business workflows in domain projects.
- **Data access layer**: Entity Framework contexts (mostly Database-First with `.edmx` and generated designers).
- **Shared platform layer**: cross-cutting concerns in `Common/MT.Common` (command/query abstractions, decorators, caching, configuration, logging helpers).

This is modularized by business area (ticketing, service inventory, customer order, billing, notifications, etc.), but deployed and developed as a set of tightly related solutions rather than independent microservices.

### Key style characteristics in this codebase
- **Hybrid presentation stack**: legacy Web Forms (`.aspx`) coexists with MVC controllers and Web API controllers.
- **Hybrid service exposure**: both SOAP/WCF endpoints and REST-style HTTP APIs are used.
- **Shared domain libraries**: many web/API apps reference common domain projects, keeping business logic centralized.
- **Evolutionary modernization**: newer APIs and controller conventions live beside older service contracts and generated data models.

## 2) Architecture Patterns

### A. N-tier / Layered architecture
The most visible architecture pattern is classic n-tier layering:

- UI/API projects call domain handlers/facades.
- Domain code coordinates business operations and validation.
- Data access is handled via EF contexts and DAL handlers.
- Shared infrastructure concerns are centralized in `MT.Common`.

Examples:
- `MyMacquarie/MT.API.Public/MT.API.Public`
- `Crisp/MT.Services/MT.Services.API`
- `Common/MT.Common/MT.Common`

### B. CQRS-oriented application layer
The codebase uses a strong **Command/Query Responsibility Segregation** pattern in many areas:

- Query handlers (`IQueryHandler<,>`) return data models.
- Command handlers (`ICommandHandler<>`) perform mutations.
- A query processor coordinates query execution in higher layers.

Examples:
- `Common/MT.Common/MT.Common/CommandQuery/ICommandHandler.cs`
- `MyMacquarie/MT.API.Public/MT.API.Public/Controllers/CustomerProblem/Query/TicketsQueryController.cs`
- Multiple `.../Dal/.../Command/...Handler.cs` and `.../Dal/.../Query/...Handler.cs` classes in domain projects.

### C. Service-Oriented Architecture (SOA) with WCF
WCF service contracts define service boundaries and operations for enterprise integration.

Examples:
- `Crisp/MT.Services/MT.Services.WCF.Server/ServiceInventory/IServiceInventory.cs`
- `Crisp/MT.Services/MT.Services.WCF.Server`
- `Crisp/MT.Services/MT.Services.WCF.Client`

### D. Database-First data model pattern
Many domain modules are built around generated EF models from `.edmx`.

Examples:
- `Crisp/MT.Crisp.Domain/MT.Crisp.Domain/Dal/Context/*.edmx`
- `Crisp/MT.Macbill.Domain/MT.Macbill.Domain/Dal/Context/*.edmx`
- `MyMacquarie/MT.Fleetview.Domain/MT.Fleetview.Domain/DAL/Context/*.edmx`

## 3) Design Patterns

### A. Command pattern
Commands encapsulate write operations and are executed by typed handlers.

- Interface-based command execution (`ICommandHandler<TCommand>`)
- Command DTO + handler implementation per use case

Example location:
- `Common/MT.Common/MT.Common/CommandQuery/ICommandHandler.cs`

### B. Query Object + Query Handler pattern
Queries are modeled as explicit objects and handled by dedicated handlers.

- Improves readability and testability for read operations
- Supports isolated optimization for query paths

Example location:
- `MyMacquarie/MT.API.Public/MT.API.Public/Controllers/CustomerProblem/Query/TicketsQueryController.cs`

### C. Decorator pattern (cross-cutting behavior)
Command handlers are wrapped with decorators for validation and transaction behavior.

Examples:
- `Common/MT.Common/MT.Common/CommandQuery/Decorators/ValidationCommandHandlerDecorator.cs`
- `Common/MT.Common/MT.Common/CommandQuery/Decorators/TransactionCommandHandlerDecorator.cs`

### D. Dependency Injection pattern
Dependency injection is used to provide handlers/services to controllers and endpoints.

- SimpleInjector is referenced and used in API projects.
- Constructors receive interfaces (`IQueryProcessor`, `IQueryHandler<,>`, etc.).

Examples:
- `MyMacquarie/MT.API.Public/MT.API.Public/MT.Api.External.csproj`
- `Crisp/MT.Services/MT.Services.API/MT.Services.Api.csproj`
- constructor injection in `TicketsQueryController` and MVC/Web controllers.

### E. Facade pattern
Facade-style abstractions are used to simplify interaction with underlying query/security systems.

Example:
- `IInputQueryFacade<...>` usage in API controllers such as `TicketsQueryController`.

### F. Repository-like DAL handler pattern (project-specific variant)
While not always a strict repository implementation, data access is abstracted behind DAL command/query handlers and context classes, which serve a repository-like role per aggregate/use case.

## Practical Summary

- **Architecture style**: Layered modular monolith with mixed legacy and modern web/service technologies.
- **Architecture patterns**: N-tier layering, CQRS-oriented handlers, SOA via WCF, and Database-First EF modeling.
- **Design patterns**: Command, Query Handler, Decorator, Dependency Injection, Facade, and repository-like DAL abstractions.

This structure is effective for a large enterprise codebase that has evolved over time and must support both legacy integrations and newer API surfaces.
