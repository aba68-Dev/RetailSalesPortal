# Cartwish Backend – Architecture Overview (Non‑Technical)

## What this backend is

This project is the **server-side API** for an e-commerce application. It:

- Accepts requests from a frontend app (web/mobile)
- Performs authentication and authorization
- Reads/writes data in a MongoDB database (users, products, carts, orders, categories)
- Returns JSON responses the frontend can render

## Architecture at a glance

### High-level style

It is a **single backend service** (“one server app”) that contains all features (not split into multiple microservices).

### Main building blocks

- **API endpoints**: handle requests like “log in”, “list products”, “checkout”
- **Middleware**: shared checks that run before endpoints (e.g., “is the user logged in?”)
- **Data models**: definitions of what a User/Product/Cart/Order looks like in the database
- **Database connection**: configuration that connects the server to MongoDB

## Request flow (simple diagram)

```text
Frontend App
   |
   |  HTTPS request (JSON)
   v
Express Server (index.js)
   |
   |-- Global middleware (CORS, JSON body parsing)
   |
   |-- Route module (users / products / cart / order / category)
          |
          |-- Optional guards (auth/admin)
          |
          |-- Business actions + Database calls (MongoDB via Mongoose)
          v
     JSON response
```

## Key responsibilities (mapped to the code)

### Entry point / wiring

- **`index.js`**: starts the server, registers middleware, and “plugs in” each feature route.

### Feature areas (what the API can do)

- **Users (`routes/users.js`)**
  - Sign up (including profile picture upload)
  - Log in
  - View “my profile” (requires login)
- **Products (`routes/products.js`)**
  - List products (supports pagination and filtering)
  - Featured products
  - Search suggestions
  - Admin-only delete (guarded by login + admin check)
- **Categories (`routes/category.js`)**
  - List categories
  - Add category
- **Cart (`routes/cart.js`)**
  - View current cart (requires login)
  - Add/remove items, increase/decrease quantity (requires login)
- **Orders (`routes/order.js`)**
  - Checkout (creates an order, reduces stock, clears cart; requires login)
  - View my orders (requires login)
  - Mark order as shipped (admin-only)

### Security checks

- **`middleware/auth.js`**: checks the request includes a valid login token (JWT). If valid, it attaches the user identity to the request.
- **`middleware/admin.js`**: blocks non-admin users for restricted actions (when enabled by configuration).

### Data storage (MongoDB)

Data is stored and queried through models:

- **`models/users.js`**: users (credentials, profile info, admin flag)
- **`models/products.js`**: products (title, price, stock, category, reviews)
- **`models/category.js`**: categories
- **`models/cart.js`**: a user’s cart (items + total)
- **`models/order.js`**: orders (items, total, status)

Database connectivity is set up in:

- **`db/connectDB.js`**: connects to MongoDB using environment configuration.

## Why this approach was chosen (benefits)

- **Simple to operate**: one backend service to run and deploy
- **Fast to build**: features live in clear modules (users/products/cart/order)
- **Reusable security**: login/admin checks are centralized in middleware

## Known trade-offs (what to watch as it grows)

- Some business logic is inside route files; as features grow, routes can become large.
- Error handling is mostly done per-endpoint; a centralized error handler could reduce duplication.

## Glossary (plain-English)

- **API**: a set of server endpoints the app calls (like “GET products”)
- **Middleware**: reusable checks/actions that run before an endpoint
- **JWT token**: a signed “proof of login” sent with requests
- **Model**: definition of data stored in the database (User, Product, etc.)
