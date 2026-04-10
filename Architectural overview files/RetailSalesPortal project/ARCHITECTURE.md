# RetailSalesPortal Architecture Guide

This document explains the architecture style, architecture pattern, and design patterns used in the current `RetailSalesPortal` project.

## 1) Architecture Style

The project uses a **Monolithic Web Application** style with **server-side rendering**.

- The entire application is deployed as one ASP.NET Core process.
- UI rendering is handled on the server using Razor Views.
- Routing, controller logic, view rendering, static files, and middleware all live in one web app.

### Why this is the current style

- The app has a single startup entry point in `Program.cs`.
- There is one web project (`RetailSalesPortal.csproj`) and no separate API/service projects.
- Request handling and page rendering are done in the same application boundary.

## 2) Architecture Pattern

The primary pattern is **ASP.NET Core MVC (Model-View-Controller)** with endpoint routing and middleware pipeline.

### MVC responsibilities in this project

- **Controller**: `Controllers/HomeController.cs`
  - Receives requests for actions like `Index`, `Privacy`, and `Error`.
  - Coordinates response flow and returns `View()`.
- **Model**: `Models/ErrorViewModel.cs`
  - Represents data passed from controller to view.
- **View**: files under `Views/`
  - Razor templates render HTML for each action.

### Request pipeline pattern

`Program.cs` configures a standard middleware pipeline:

1. Environment-aware exception handling (`UseExceptionHandler` in production).
2. Security and transport middleware (`UseHsts`, `UseHttpsRedirection`).
3. Static asset handling (`UseStaticFiles`).
4. Endpoint routing (`UseRouting`, `MapControllerRoute`).

This is the conventional **middleware + MVC endpoint** architecture common in ASP.NET Core.

## 3) Design Patterns Used

Below are the key design patterns visible in the current code.

### 3.1 Dependency Injection (DI)

- `HomeController` receives `ILogger<HomeController>` via constructor injection.
- The app uses the built-in ASP.NET Core IoC container configured during startup.
- Benefit: loose coupling and easier testing/substitution of dependencies.

### 3.2 Front Controller

- ASP.NET Core routing and middleware act as a centralized request entry point.
- Requests are dispatched to the right controller/action based on route templates.
- Benefit: consistent cross-cutting behavior (security, error handling, logging pipeline hooks).

### 3.3 Convention over Configuration

- Default controller route pattern: `{controller=Home}/{action=Index}/{id?}`.
- View discovery follows MVC conventions (`Views/{Controller}/{Action}.cshtml`).
- Benefit: less boilerplate and predictable project structure.

### 3.4 Model-View Separation (MVC separation of concerns)

- Controllers handle request orchestration.
- Models carry view data.
- Views handle rendering only.
- Benefit: cleaner code organization and easier maintenance.

### 3.5 Attribute-based Behavioral Configuration

- `[ResponseCache(...)]` on `Error()` action controls response caching behavior declaratively.
- Benefit: behavior is explicit at action level without duplicating pipeline logic.

## 4) Current Maturity and Next Architecture Steps

The architecture is currently a clean **baseline MVC template**. As features grow, typical next steps are:

- Introduce an **Application/Service layer** for business logic (keep controllers thin).
- Add a **Data Access layer** (Repository/Unit of Work or EF Core DbContext abstractions) when persistent data is introduced.
- Add **feature folders** (by business capability) if controller/view count grows significantly.
- Add **automated tests** around controllers/services to protect behavior.

## 5) Quick Mapping (File to Concept)

- `Program.cs` -> Composition root, middleware pipeline, routing configuration.
- `Controllers/HomeController.cs` -> MVC controller and action endpoints.
- `Models/ErrorViewModel.cs` -> View model/data carrier.
- `Views/Home/*.cshtml`, `Views/Shared/*.cshtml` -> Presentation templates.

## 6) Request Flow Diagram

```mermaid
flowchart LR
    A[Browser Request] --> B[Kestrel / ASP.NET Core Host]
    B --> C[Middleware Pipeline]
    C --> D[Routing]
    D --> E[HomeController Action]
    E --> F[Model Creation / ViewModel]
    F --> G[Razor View Rendering]
    G --> H[HTML Response]

    C --> C1[Exception Handling]
    C --> C2[HTTPS Redirection]
    C --> C3[Static Files]
```

### Reading the diagram

- Request enters the host, then passes through middleware configured in `Program.cs`.
- Routing resolves the target action in `HomeController`.
- The action optionally prepares model data and returns a Razor view.
- Razor renders HTML and sends it back to the browser as the response.

## 7) Target Future Layered Architecture (Optional)

```mermaid
flowchart TB
    UI[Presentation Layer\nControllers + Razor Views]
    APP[Application Layer\nUse Cases / Services]
    DOMAIN[Domain Layer\nBusiness Rules / Entities]
    DATA[Data Layer\nRepositories + EF Core DbContext]
    EXT[External Systems\nDatabase / APIs]

    UI --> APP
    APP --> DOMAIN
    APP --> DATA
    DATA --> EXT
```

### How to use this target model

- Keep controllers focused on HTTP concerns and delegate business workflows to application services.
- Keep business rules in domain objects/services so they are reusable and testable.
- Keep persistence concerns in repositories/data layer so storage changes do not ripple through UI logic.

