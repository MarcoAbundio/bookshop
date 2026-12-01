<div align="center">

# 📚 BookShop

**A full-stack online bookstore — browse, cart, checkout, and manage inventory from a single codebase.**

A modern ASP.NET Core Web API paired with a fast React single-page application, built around clean REST design, JWT authentication, and a pragmatic domain model.

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![EF Core](https://img.shields.io/badge/EF_Core-10-512BD4?style=flat-square)](https://learn.microsoft.com/ef/core/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#contributing)

</div>

---

## Overview

**BookShop** is a complete e-commerce application for selling books. It ships with a public storefront, a customer account area, and an admin back office — all powered by a single ASP.NET Core API.

The backend demonstrates a production-minded architecture: JWT authentication with rotating refresh tokens, role- and ownership-based authorization, server-side pagination and sorting, soft deletes, transactional order processing, and consistent `ProblemDetails` error responses. The frontend is a typed React application using TanStack Query for server state, React Hook Form + Zod for validation, and Tailwind CSS for the UI.

---

## Features

### 🛍️ Storefront

- **Catalog browsing** with infinite scroll and paginated loading
- **Search** by book title prefix or author name
- **Genre filters** and configurable sorting
- **Book detail pages** with authors, genres, publisher, price, and stock
- **Shopping cart** with stock-aware quantity validation
- **Guest-friendly browsing** — the catalog is fully public

### 👤 Customer accounts

- Sign up, log in, and log out
- **Automatic session refresh** — the client transparently renews expired access tokens and retries the original request
- Profile overview with account details
- **Address book** management (create, edit, soft-delete)
- **Order history** with status timeline
- **Checkout** from the cart using a saved shipping address
- Responsive layout with light/dark theme support

### 🛠️ Admin back office

- **Genre, author, and publisher** management
- **Book** management with cover images, ISBN, pricing, and stock
- **Order management** — filter orders, inspect line items, and update order and payment status
- Role-protected routes (`/admin/**`) and endpoints
- Sidebar-based admin layout with paginated data tables

### ⚙️ Engineering highlights

- **JWT auth with refresh-token rotation** — tokens delivered as `HttpOnly` cookies for the web client and returned in the response body for mobile clients
- **Soft delete everywhere** via a `Deleted` timestamp and EF Core global query filters
- **Dynamic sorting** backed by an allow-list, so clients cannot sort on arbitrary columns
- **Paged responses** with `TotalCount`, `TotalPages`, `HasPrevious`, and `HasNext`
- **Transactional checkout** that re-validates and decrements stock atomically
- **Centralized exception handling** that maps domain exceptions to RFC 7807 `ProblemDetails`
- **Database migrations and seeding** applied automatically on startup
- **HTTP request collections** (`.http` files) for every endpoint group

---

## Tech Stack

| Layer | Technology |
|---|---|
| **API** | ASP.NET Core 10, C# |
| **Data access** | Entity Framework Core 10, SQLite |
| **Identity** | ASP.NET Core Identity + JWT Bearer |
| **Validation & errors** | Data annotations, custom exceptions, `ProblemDetails` |
| **UI** | React 19, TypeScript, Vite 8 |
| **Styling** | Tailwind CSS 4, shadcn-style component primitives, `lucide-react` |
| **Server state** | TanStack Query 5 |
| **Forms** | React Hook Form + Zod |
| **Routing** | React Router 7 |
| **UI utilities** | `date-fns`, `react-day-picker`, `@base-ui/react` |
| **Quality** | ESLint, Prettier (with Tailwind plugin), `tsc` strict type checking |

---

## Architecture

```
┌──────────────────────────┐      HTTPS / JSON       ┌───────────────────────────┐
│     BookShop.Client      │ ──────────────────────▶ │       BookShop.Api        │
│  React 19 + Vite + TS    │ ◀────────────────────── │   ASP.NET Core Web API    │
│  TanStack Query          │  HttpOnly auth cookies  │   EF Core + Identity      │
└──────────────────────────┘                         └─────────────┬─────────────┘
                                                                   │
                                                             ┌─────▼─────┐
                                                             │  SQLite   │
                                                             └───────────┘
```

The client talks to the API through a single `apiFetch` wrapper (`src/lib/apiClient.ts`) that:

1. Sends cookies automatically (`credentials: "include"`),
2. Detects `401 Unauthorized`,
3. Calls `/api/auth/refresh` **once** (concurrent refreshes are de-duplicated),
4. Retries the original request exactly once.

### Project structure

```
BookShop/
├── BookShop.Api/
│   ├── Configurations/      # EF Core entity configurations (indexes, relations)
│   ├── Constants/           # Roles, order status, payment status/method enums
│   ├── Controllers/         # REST endpoints
│   ├── Data/                # DbSeeder (roles, admin user, demo catalog)
│   ├── Exceptions/          # Domain exceptions + ProblemDetails handler
│   ├── Helpers/             # PagedList, SortHelper
│   ├── HttpFiles/           # .http request collections per resource
│   ├── Mappers/             # Entity → DTO mapping
│   ├── Migrations/          # EF Core migrations
│   ├── Models/
│   │   ├── DTOs/            # Request/response contracts
│   │   ├── Entities/        # Domain entities
│   │   └── AppDbContext.cs
│   ├── Services/            # TokenService (issue, rotate, cookies)
│   └── Program.cs           # Composition root & middleware pipeline
│
├── BookShop.Client/
│   └── src/
│       ├── admin/           # Admin order management
│       ├── addresses/       # Address book module
│       ├── auth/            # Login, signup, account, session refresh
│       ├── author/          # Author CRUD (admin)
│       ├── book/            # Book CRUD (admin)
│       ├── cart/            # Cart state and UI
│       ├── catalog/         # Public storefront
│       ├── components/      # Shared UI primitives
│       ├── dashboard/       # Admin landing page
│       ├── genres/          # Genre CRUD (admin)
│       ├── lib/             # apiFetch, helpers
│       ├── orders/          # Checkout, order history, tracking
│       ├── pages/           # Static and legal pages
│       ├── publisher/       # Publisher CRUD (admin)
│       ├── routes/          # Route table and auth/role guards
│       └── shared/          # Layout, navbar, footer, theme toggle
│
├── ApiDocs/                 # Detailed endpoint documentation
├── BookShop.slnx            # Solution file (API)
└── README.md
```

> Each frontend feature folder follows the same pattern: `api/` → `hooks/` → `types/` → `ui/`, keeping data access, server state, validation, and presentation clearly separated.

---

## Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0 or later |
| [Node.js](https://nodejs.org/) | 20 or later (LTS recommended) |
| npm | Bundled with Node.js |

No database server is required — the app uses a local **SQLite** file that is created automatically on first run.

### 1. Clone the repository

```bash
git clone <repository-url> BookShop
cd BookShop
```

### 2. Run the API

```bash
dotnet restore
dotnet run --project BookShop.Api --launch-profile https
```

On startup the API will:

- Apply any pending EF Core migrations,
- Create `Bookshop.db` if it does not exist,
- Seed roles, the admin account, and a small demo catalog.

The API is available at:

| Profile | URLs |
|---|---|
| `https` (recommended) | `https://localhost:7084` · `http://localhost:5288` |
| `http` | `http://localhost:5288` |

> If HTTPS fails with a certificate warning, trust the development certificate once:
>
> ```bash
> dotnet dev-certs https --trust
> ```

An OpenAPI document is generated in development by `Microsoft.AspNetCore.OpenApi` (default: `/openapi/v1.json`).

### 3. Run the client

In a second terminal:

```bash
cd BookShop.Client
npm install
```

Create a `.env` file pointing at the API:

```dotenv
# BookShop.Client/.env
VITE_API_BASE_URL=https://localhost:7084
```

> If you prefer the HTTP-only profile, use `http://localhost:5288` instead.
> This file is ignored by Git — never commit environment-specific secrets.

Start the dev server:

```bash
npm run dev
```

The storefront is now available at **http://localhost:5173**.

### 4. Sign in

A seeded administrator is created **only if the database has no users**:

| Field | Value |
|---|---|
| Email | `admin@example.com` |
| Password | `Admin@123` |

> ⚠️ Change these credentials immediately in any environment beyond local development.

New customers can sign up from `/signup`, while the seeded administrator can reach the back office at **http://localhost:5173/admin**.

---

## Configuration

### API — `BookShop.Api/appsettings.json`

| Key | Default | Description |
|---|---|---|
| `JWT:Secret` | Development-only value | Symmetric signing key for JWTs |
| `JWT:ValidIssuer` | `https://localhost:7084` | Expected token issuer |
| `JWT:ValidAudience` | `https://localhost:7084` | Expected token audience |
| `JWT:AccessTokenExpiryMinutes` | `15` | Access token lifetime |
| `JWT:RefreshTokenExpiryMinutes` | `10080` | Refresh token lifetime (7 days) |

Additional settings are currently defined in code:

- **Database** — `Data Source=Bookshop.db` (see `Program.cs`)
- **CORS** — allows `http://localhost:5173` with credentials

For production, override secrets with environment variables or [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) instead of committing them:

```bash
dotnet user-secrets --project BookShop.Api set "JWT:Secret" "<strong-random-secret>"
```

### Client — `BookShop.Client/.env`

| Variable | Required | Description |
|---|---|---|
| `VITE_API_BASE_URL` | Yes | Base URL of the API, e.g. `https://localhost:7084` |

---

## API Reference

All endpoints are prefixed with `/api`. JSON enum values are serialized as strings.

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Public | Register a new customer |
| `POST` | `/api/auth/login` | Public | Obtain an access + refresh token |
| `POST` | `/api/auth/refresh` | Public | Rotate tokens using a refresh token |
| `POST` | `/api/auth/token/revoke` | Authenticated | Revoke the stored refresh token |
| `POST` | `/api/auth/logout` | Authenticated | Revoke tokens and clear cookies |
| `GET` | `/api/auth/me` | Authenticated | Current user profile and roles |

The web client authenticates with **`HttpOnly` cookies** (`accessToken`, `refreshToken`). Mobile clients can instead read the tokens from the JSON response body and send the access token as `Authorization: Bearer <token>`.

See [`ApiDocs/Authentication.md`](ApiDocs/Authentication.md) for the full request/response contract.

### Resources

| Group | Base route | Read access | Write access |
|---|---|---|---|
| Books | `/api/books` | Public | Admin |
| Authors | `/api/authors` | Public | Admin |
| Genres | `/api/genres` | Public | Admin |
| Publishers | `/api/publishers` | Public | Admin |
| Cart | `/api/cart` | Authenticated | Authenticated |
| Orders | `/api/orders` | Authenticated | Authenticated |
| Addresses | `/api/addresses` | Authenticated | Authenticated |
| Admin orders | `/api/admin/orders` | Admin | Admin |
| Enums | `/api/enums` | Public | — |

### Example: browse the catalog

```bash
curl "http://localhost:5288/api/books?pageNumber=1&pageSize=12&searchTerm=dune&genreIds=3&sortBy=title"
```

Query parameters:

| Parameter | Default | Notes |
|---|---|---|
| `pageNumber` | `1` | Values below `1` are clamped to `1` |
| `pageSize` | `5` | Capped at `50` |
| `searchTerm` | — | Matches title prefix or author name |
| `genreIds` | — | Repeatable: `?genreIds=1&genreIds=3` |
| `sortBy` | — | Whitelisted per resource, e.g. `title`, `title desc` |

```json
{
  "items": [
    {
      "id": 2,
      "title": "Dune",
      "isbn": "9780441172719",
      "price": 15.99,
      "stockQuantity": 40,
      "publisherName": "Ace Books",
      "authors": [{ "id": 2, "name": "Frank Herbert" }],
      "genres": [{ "id": 3, "name": "Science Fiction" }]
    }
  ],
  "totalCount": 1,
  "pageNumber": 1,
  "pageSize": 12,
  "totalPages": 1,
  "hasPrevious": false,
  "hasNext": false
}
```

### Example: log in and call a protected endpoint

```bash
# Store the auth cookies in a jar
curl -c cookies.txt -X POST http://localhost:5288/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin@example.com","password":"Admin@123"}'

# Reuse them
curl -b cookies.txt http://localhost:5288/api/auth/me
```

---

## Domain Model

```
Book ──< BookAuthor >── Author
  │
  ├──< BookGenre >── Genre
  │
  └── Publisher

User ──< Address
  │
  ├── Cart ──< CartItem >── Book
  │
  └── Order ──< OrderItem >── Book
```

Key behaviors:

- **Soft delete** — `Deleted` is set instead of removing rows; global query filters hide deleted records, while `IgnoreQueryFilters()` is used where needed (for example, resurrecting a previously deleted cart item).
- **Auditing** — `Created` and `Updated` timestamps are maintained automatically in `AppDbContext.SaveChanges`.
- **Checkout** — runs in a transaction: validates address ownership, verifies stock, decrements inventory with atomic `ExecuteUpdate`, converts cart items into order items, and clears the cart.
- **Order lifecycle** — `Pending → Confirmed → Processing → Shipped → Delivered`, with `Cancelled` and `Returned` terminal states. Payment is currently **cash on delivery** with `Pending / Paid / Failed` status.

---

## Available Scripts

### Client (`BookShop.Client`)

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run format` | Format with Prettier |
| `npm run typecheck` | Run TypeScript without emitting files |

### API (`BookShop.Api`)

| Command | Description |
|---|---|
| `dotnet run --project BookShop.Api` | Start the API |
| `dotnet build` | Compile the solution |
| `dotnet ef migrations add <Name> --project BookShop.Api` | Add a migration |
| `dotnet ef database update --project BookShop.Api` | Apply migrations manually |

> Migrations are also applied automatically at startup by `DbSeeder`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Browser blocks auth cookies | API served over HTTPS but client/API origins mismatched | Use the `https` profile and trust the dev certificate |
| `CORS` error in the console | Client is not running on `http://localhost:5173` | Use the default Vite port or update the CORS policy in `Program.cs` |
| `401` on every request | Missing/expired session | Log in again at `/login`; the client refreshes tokens automatically when possible |
| Empty catalog | Database created before seed data existed | Delete `Bookshop.db` and restart the API |
| `dotnet ef` not found | EF tooling not installed | `dotnet tool install --global dotnet-ef` |

---

## Roadmap

- [ ] Online payment provider integration (cash on delivery today)
- [ ] Admin dashboard metrics (revenue, low stock, recent orders)
- [ ] Complete the change-password flow (current page is a placeholder)
- [ ] Automated test suites for API and client
- [ ] Docker Compose setup for one-command local startup
- [ ] Production hardening: rotated JWT secret, `SameSite=Strict` cookies, rate limiting

---

## Contributing

Contributions are welcome. To keep the codebase consistent:

1. Create a feature branch: `git checkout -b feature/my-change`
2. Match the existing folder conventions (`api/`, `hooks/`, `types/`, `ui/`).
3. Run `npm run lint`, `npm run typecheck`, and `dotnet build` before committing.
4. Use clear commit messages and open a pull request describing the change and its motivation.

Please avoid committing local databases (`Bookshop.db*`), `.env` files, or build artifacts.

---

## License

No license file is currently included in this repository. If you plan to publish or share the project, add a `LICENSE` file to make the terms explicit.

<div align="center">

**Built with ASP.NET Core and React.**

</div>
