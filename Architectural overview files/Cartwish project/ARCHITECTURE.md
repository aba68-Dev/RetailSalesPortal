# Cartwish Backend Architecture

This document explains the architecture style, architecture patterns, and design patterns used in this project.

## 1) Architecture Style

### Style: Layered Monolith (API-Centric)

The project is implemented as a **single deployable Node.js service** using Express and MongoDB.  
It follows a practical layered backend flow:

- **Entry/Composition Layer**: `index.js` wires middleware, static file serving, and route modules.
- **API Layer (HTTP Endpoints)**: files under `routes/` define request handling for each domain (`users`, `products`, `cart`, `order`, `category`).
- **Domain/Data Layer**: files under `models/` define Mongoose schemas/models used by route handlers.
- **Infrastructure Layer**: `db/connectDB.js` handles database connection and environment-driven config.

Why this is a layered monolith:

- One runtime process (`index.js`) hosts all business capabilities.
- Domain concerns are split by folders/modules, but not by separate microservices.
- Data access is performed directly through Mongoose models from route handlers.

## 2) Architecture Patterns

### Pattern A: Feature-Oriented Route Modules

Each feature has its own route module:

- `routes/users.js`
- `routes/products.js`
- `routes/cart.js`
- `routes/order.js`
- `routes/category.js`

These are mounted in `index.js` under versionless API prefixes like `/api/user` and `/api/products`.  
This keeps endpoint definitions grouped by business capability.

### Pattern B: Router -> Middleware -> Handler Pipeline

Request processing follows Express pipeline composition:

1. Global middleware (`cors`, `body-parser`) in `index.js`
2. Route-level middleware (e.g., `auth`, `admin`) in route files
3. Async route handlers that run business logic and persistence
4. JSON HTTP response

This creates clear execution order and reusable request guards.

### Pattern C: Model-Centric Persistence with ODM

The data layer uses Mongoose models (`User`, `Product`, `Category`, `Cart`, `Order`) and relationships via `ObjectId` refs.

Common operations include:

- `find`, `findById`, `findOne`
- `countDocuments`
- `populate`
- `save`, `findByIdAndDelete`

This is a straightforward ODM-centric persistence pattern, where route handlers orchestrate query and update operations directly.

## 3) Design Patterns

### Pattern 1: Middleware Chain (Chain of Responsibility)

`auth` and `admin` middleware encapsulate cross-cutting concerns:

- Authentication (`middleware/auth.js`) verifies JWT and attaches `req.user`
- Authorization (`middleware/admin.js`) blocks non-admin users for protected routes

Handlers stay focused on feature logic while access control is centralized and reusable.

### Pattern 2: Factory Method (Express Router Factory)

Each route module calls `express.Router()` to create a router instance, then exports it.  
This acts as a factory-created component per bounded API area.

### Pattern 3: Active Record-Like Model Usage via Mongoose

Models expose behavior for persistence directly (`new Model(...)`, `.save()`, static query methods).  
Route handlers use these model methods without an explicit repository/service abstraction.

### Pattern 4: Adapter Pattern (Framework/Library Adapters)

The project adapts third-party concerns into app flow:

- `multer` storage callbacks adapt multipart uploads into local file storage and request metadata (`req.filename`)
- `jsonwebtoken` adapts token validation/signing to app auth flow
- Mongoose adapts MongoDB documents to JavaScript model objects

## 4) Current Architectural Characteristics

### Strengths

- Simple and quick to navigate for small-to-medium scope.
- Low overhead: fewer abstraction layers, faster iteration.
- Clear separation between routing, middleware, and schema definitions.

### Trade-offs

- Route files contain both HTTP and business logic, so modules can grow large.
- No dedicated service/repository layer, which can reduce testability and reuse at scale.
- No global error-handling middleware; many handlers duplicate `try/catch` response logic.

## 5) Suggested Evolution (Optional)

If the codebase grows, consider evolving toward:

1. **Service Layer** per domain (`services/`) for business rules.
2. **Repository Layer** (optional) for data access boundaries.
3. **Validation Layer** (`Joi`/`zod`) for request payload contracts.
4. **Centralized Error Middleware** for consistent API error envelopes.
5. **Versioned API Namespace** (e.g., `/api/v1`) for future compatibility.

This preserves the current style while improving maintainability at larger scale.
