# 🚚 TransitCore

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2019%2B-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/API-Swagger-85EA2D?logo=swagger&logoColor=black)](#api-overview)
[![User Manual](https://img.shields.io/badge/📖%20User%20Manual-Open-2ea44f)](https://transit-user-manual.vercel.app/)

TransitCore is a freight-carrier / transport management system. It covers the whole life of a load: fleet and drivers, routes and trips, shipments and consignment notes, freight calculation, invoicing and payments, hired trucks and vendor bills, empty-km claims, compliance documents (e-way bills), reporting and administration.

> 📖 **User manual:** <https://transit-user-manual.vercel.app/>
> Read this to learn how to *use* the application. The rest of this README explains how to *run and develop* it.

---

## Table of contents

1. [What's in this repository](#whats-in-this-repository)
2. [Features](#features)
3. [Tech stack](#tech-stack)
4. [Prerequisites](#prerequisites)
5. [Quick start](#quick-start)
6. [Configuration](#configuration)
7. [Demo accounts and roles](#demo-accounts-and-roles)
8. [Running the tests](#running-the-tests)
9. [Standalone Windows build](#standalone-windows-build)
10. [Project structure](#project-structure)
11. [API overview](#api-overview)
12. [Database notes](#database-notes)
13. [Troubleshooting](#troubleshooting)

---

## What's in this repository

This is a single repository (monorepo) with two applications and the database scripts:

| Folder | Contents |
|---|---|
| [`TransitCore/`](TransitCore/) | .NET backend (`TransitCore.Api`, `.Application`, `.Domain`, `.Infrastructure`, `.Tests`) and the SQL Server scripts in [`TransitCore/database/`](TransitCore/database/) |
| [`TransitCore.Web/`](TransitCore.Web/) | Angular frontend |

```
transitcore/
├── TransitCore/        <- backend + database scripts
└── TransitCore.Web/    <- Angular frontend
```

Keep the two folders side by side. The [standalone build](#standalone-windows-build) looks for the frontend's build output at `..\..\TransitCore.Web\dist` relative to `TransitCore/TransitCore.Api`.

## Features

- **Identity and access** – login with JWT, user management (create, edit, activate/deactivate, assign roles, reset password), role-based access control enforced in both the UI and the API.
- **Fleet** – vehicle types, vehicles, drivers, fleet utilisation; vehicle documents, maintenance and fuel logs; driver licence expiry tracking and driver performance stats.
- **Operations** – routes (with stops), trips (filtering, pagination, status history and transitions, expenses and advances, trip documents and incidents), dispatch conflict detection, shipments with line items, proof of delivery (signature capture and photos), bulk vehicle-order upload.
- **Freight** – consignment notes and parties, freight calculation and shipment charges, capacity/volume checks per trip stop.
- **Billing** – customers (with credit limit), rate cards (specificity-ranked matching), invoices, generate-invoice-from-shipments, server-side invoice PDF, payments with automatic status transitions, aging report, driver settlement.
- **Vendors and claims** – hired trucks, vendors and vendor bills, empty-km claims.
- **Compliance** – required compliance document types, compliance documents and e-way bills.
- **Reports** – revenue by period, driver settlement summary, fleet utilisation trend, shipment volume trend.
- **Admin** – master-data CRUD for the lookup tables (regions, branches, designations, countries, cities, status codes, units of measure, …).
- **Global search** and **public shipment tracking** (`/track`, no login required).
- **UI** – light/dark theme, collapsible sidebar, server-side paginated data tables with column show/hide and CSV export.

### How the pieces fit together

```mermaid
flowchart LR
    C[Customer] --> S[Shipment /<br/>Consignment Note]
    R[Route] --> T[Trip]
    V[Vehicle] --> T
    D[Driver] --> T
    S --> T
    T --> POD[Proof of Delivery]
    S --> FC[Freight Calculation<br/>+ Rate Card]
    FC --> I[Invoice]
    I --> P[Payment]
    I --> AG[Aging Report]
    T --> DS[Driver Settlement]
    HT[Hired Truck /<br/>Vendor] --> VB[Vendor Bill]
    T -.-> EK[Empty-km Claim]

    classDef fleet fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef ops fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef bill fill:#fef3c7,stroke:#d97706,color:#78350f;
    class V,D,HT fleet;
    class R,T,S,POD,EK ops;
    class C,FC,I,P,AG,DS,VB bill;
```

<sub>🔵 Fleet &nbsp; 🟢 Operations &nbsp; 🟡 Billing</sub>

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21, Angular Material, Chart.js, Vitest |
| Backend | ASP.NET Core Web API on **.NET 10**, JWT bearer authentication, Swagger/OpenAPI |
| Data access | Hand-written **stored procedures** through a small `SqlDataAccess` wrapper (no Entity Framework) |
| Database | Microsoft SQL Server 2019+ (or SQL Server LocalDB) |
| Tests | xUnit (backend), Vitest via `ng test` (frontend) |

The backend follows a clean one-way dependency flow: `Api → Application ← Infrastructure`, with `Application` and `Infrastructure` both depending on `Domain`.

### Architecture

```mermaid
flowchart TB
    subgraph Browser
        UI[Angular 21 + Material<br/>TransitCore.Web]
    end
    subgraph Backend[.NET 10 backend - TransitCore/]
        API[TransitCore.Api<br/>Controllers · JWT · Swagger]
        APP[TransitCore.Application<br/>Services · DTOs · business rules]
        INF[TransitCore.Infrastructure<br/>Repositories · SqlDataAccess · PDF · files]
        DOM[TransitCore.Domain<br/>Entities]
    end
    DB[(SQL Server<br/>TransitCoreDb<br/>stored procedures)]

    UI -- "HTTPS/HTTP + Bearer JWT<br/>/api/v1/*" --> API
    API --> APP
    INF -. implements .-> APP
    API --> INF
    APP --> DOM
    INF --> DOM
    INF -- ADO.NET --> DB
```

### Typical request

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Angular app
    participant A as TransitCore.Api
    participant S as Application service
    participant R as Repository
    participant D as SQL Server

    U->>W: Sign in
    W->>A: POST /api/v1/auth/login
    A->>D: auth.usp_GetUserForLogin
    D-->>A: hash + salt + roles
    A-->>W: JWT (8 h)
    U->>W: Open Trips
    W->>A: GET /api/v1/ops/trips (Bearer JWT)
    A->>A: Validate token + role
    A->>S: Get paged trips
    S->>R: Query
    R->>D: EXEC ops.usp_* (stored procedure)
    D-->>R: Rows
    R-->>A: PagedResult
    A-->>W: JSON
```

## Prerequisites

Install these before you start:

| Tool | Version | Notes |
|---|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | **10.0** | `dotnet --version` should print `10.x` |
| [Node.js](https://nodejs.org/) | a version supported by Angular 21 (current LTS is fine) | includes `npm` |
| SQL Server | 2019 or newer | Express, Developer, or **LocalDB** all work. LocalDB is installed with Visual Studio or the SQL Server Express installer |
| `sqlcmd` **or** SSMS | any | used to create the database schema and seed data |
| Git | any | |

Windows is the primary development platform (the default connection string uses LocalDB, which is Windows-only). On Linux/macOS, use a SQL Server container or remote instance and set the connection string yourself.

## Quick start

```mermaid
flowchart LR
    A[1 · Clone] --> B[2 · Create DB<br/>+ run-all.sql]
    B --> C[3 · Set Jwt:Key<br/>user-secrets]
    C --> D[4 · dotnet run<br/>:5297]
    D --> E[5 · npm start<br/>:4200]
    E --> F[🎉 Sign in]
```

### 1. Clone the repository

```bash
git clone https://github.com/RamTiwari16/transitcore.git
cd transitcore
```

All commands below are run from this folder (the repository root).

### 2. Create the database

Create an empty database named `TransitCoreDb`:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -Q "CREATE DATABASE TransitCoreDb"
```

Then run the schema, stored procedures and seed data. `run-all.sql` includes every script in the correct order using `:r` directives, which use paths relative to the file, so **run it from inside the `database` folder**:

```powershell
cd TransitCore\database
sqlcmd -S "(localdb)\MSSQLLocalDB" -d TransitCoreDb -E -i run-all.sql
```

(Using SSMS instead? Open `run-all.sql`, enable **Query → SQLCMD Mode**, select `TransitCoreDb`, and execute.)

Every script is idempotent, so re-running `run-all.sql` is safe.

> Not using LocalDB? Replace `(localdb)\MSSQLLocalDB` with your server name (for example `localhost` or `.\SQLEXPRESS`) and change the connection string as described in [Configuration](#configuration).

### 3. Set the JWT signing key

The committed `appsettings.json` deliberately leaves `Jwt:Key` empty so no secret is ever checked in. Store your own key with .NET user-secrets (the project already has a `UserSecretsId`):

```powershell
cd TransitCore\TransitCore.Api
dotnet user-secrets set "Jwt:Key" "<a long random string, at least 32 characters>"
```

Without this the API cannot sign or validate tokens and login will fail.

### 4. Run the API

```powershell
cd TransitCore\TransitCore.Api
dotnet run --launch-profile http
```

- API: <http://localhost:5297>
- Swagger UI: <http://localhost:5297/swagger>

The `http` profile is the one the frontend is configured to use. The `https` profile (`https://localhost:7195`) works too if you have trusted the ASP.NET Core dev certificate (`dotnet dev-certs https --trust`); if you use it, update `apiUrl` in the frontend's `src/environments/environment.ts`.

### 5. Run the frontend

In a second terminal:

```powershell
cd TransitCore.Web
npm install
npm start
```

Open <http://localhost:4200> and sign in with one of the [demo accounts](#demo-accounts-and-roles).

The dev frontend calls the API at `http://localhost:5297` (set in `src/environments/environment.ts`). The API's CORS policy allows any origin, so no proxy is needed.

## Configuration

### Backend (`TransitCore.Api`)

| Setting | Where | Purpose |
|---|---|---|
| `ConnectionStrings:TransitCoreDb` | `appsettings.Development.json` (LocalDB by default) | SQL Server connection string |
| `Jwt:Key` | **user-secrets** (dev) / environment variable or `appsettings.Production.json` (prod) | HMAC signing key. Keep it secret, at least 32 characters |
| `Jwt:Issuer`, `Jwt:Audience` | `appsettings.json` | token issuer and audience (`TransitCoreApi` / `TransitCoreUsers`) |
| `Jwt:ExpiresInHours` | `appsettings.json` | token lifetime, default 8 hours |

Any setting can also be supplied as an environment variable using double underscores, for example `Jwt__Key` and `ConnectionStrings__TransitCoreDb`.

Default development connection string:

```
Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=TransitCoreDb;Integrated Security=True;TrustServerCertificate=True;
```

For a full SQL Server instance with SQL authentication, override it with user-secrets:

```powershell
dotnet user-secrets set "ConnectionStrings:TransitCoreDb" "Server=localhost;Database=TransitCoreDb;User Id=<user>;Password=<password>;TrustServerCertificate=True;"
```

`appsettings.Production.json` holds real secrets and is **git-ignored**. Create your own copy on each deployment machine.

### Frontend (`TransitCore.Web`)

| File | Used by | Key setting |
|---|---|---|
| `src/environments/environment.ts` | `npm start`, `ng build --configuration development` | `apiUrl: 'http://localhost:5297'` |
| `src/environments/environment.prod.ts` | `npm run build` (production) | `apiUrl: ''` (same host as the API, used by the standalone build) |

If you host the Angular app and the API on **separate** hosts in production, set `apiUrl` in `environment.prod.ts` to the API's absolute URL.

## Demo accounts and roles

Seeded by `database/03-seed/002_identity_seed.sql`. These are **for local development only**. Change or remove them before using the system in any shared environment.

| Email | Password | Role |
|---|---|---|
| `admin@transitcore.local` | `Admin@123` | Admin |
| `manager@transitcore.local` | `Manager@123` | Manager |
| `ops@transitcore.local` | `User@123` | User |

| Role | Access |
|---|---|
| **Admin** | everything, including User Management and Master Data (`/admin`) |
| **Manager** | everything except `/admin`, including Reports (`/reports`) |
| **User** | day-to-day operations (fleet, ops, billing, vendors, claims) |

Access at a glance:

| Area | Admin | Manager | User |
|---|:---:|:---:|:---:|
| Dashboard, Fleet, Ops, Billing, Vendors, Claims | ✅ | ✅ | ✅ |
| Reports (`/reports`) | ✅ | ✅ | ❌ |
| User Management and Master Data (`/admin`) | ✅ | ❌ | ❌ |
| Public shipment tracking (`/track`) | no login needed | no login needed | no login needed |

The seed data also includes sample vehicles, drivers, customers, routes, trips, shipments and invoices so every screen has something to show.

## Running the tests

Backend (xUnit):

```powershell
cd TransitCore
dotnet build TransitCore.slnx
dotnet test TransitCore.slnx
```

Frontend (Vitest):

```powershell
cd TransitCore.Web
npm test
```

Production build of the frontend:

```powershell
cd TransitCore.Web
npm run build        # output: dist/transitcore-web/browser
```

> The backend unit tests cover pure logic (freight calculation, rate-card matching, financial-year calculation, DTO calculations) and do not need a database. Anything touching stored procedures is verified against a real SQL Server.

## Standalone Windows build

TransitCore can be published as a **single self-contained `.exe`** that serves both the API and the Angular app from one process. The target machine needs only SQL Server LocalDB. It does not need the .NET runtime, Node.js or a separate web server.

1. **Build the frontend** (the `TransitCore` and `TransitCore.Web` folders must stay side by side, see [layout](#whats-in-this-repository)):

   ```powershell
   cd TransitCore.Web
   npm install
   npm run build
   ```

2. **Publish the backend**:

   ```powershell
   cd TransitCore\TransitCore.Api
   dotnet publish -c Release -p:PublishProfile=win-x64-standalone
   ```

   The output is in `TransitCore.Api\bin\Release\net10.0\win-x64\publish\`. The Angular build is copied into its `wwwroot` automatically, and every SQL script from `database/` is embedded in the exe.

3. **Provide production settings** next to the exe. Create `appsettings.Production.json` (it is git-ignored) with your own values:

   ```json
   {
     "Jwt": { "Key": "<a long random string, at least 32 characters>" },
     "ConnectionStrings": {
       "TransitCoreDb": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=TransitCoreDb;Integrated Security=True;TrustServerCertificate=True;"
     }
   }
   ```

   Or set the `Jwt__Key` and `ConnectionStrings__TransitCoreDb` environment variables instead.

4. **Run `TransitCore.Api.exe`.** On launch, outside the Development environment, it:
   - creates `TransitCoreDb` if it doesn't exist,
   - runs every schema/procedure/seed script (all idempotent, so this is safe on every start and picks up new scripts after an upgrade),
   - serves the app and opens your default browser at the URL printed in the console.

LocalDB can be installed on its own via the *SQL Server Express LocalDB* option of the SQL Server Express installer.

What the standalone exe does on every start:

```mermaid
flowchart TD
    A[Start TransitCore.Api.exe] --> B{TransitCoreDb exists?}
    B -- No --> C[CREATE DATABASE]
    B -- Yes --> D[Verify up to date]
    C --> E[Run schema, procedures and seed scripts<br/>idempotent]
    D --> E
    E --> F[Serve API + Angular app on one port]
    F --> G[Open default browser]
```

## Project structure

```
transitcore/
├── README.md
├── TransitCore/                          Backend
│   ├── TransitCore.slnx                  Solution file
│   ├── TransitCore.Api/                  ASP.NET Core host: controllers, startup, error handling, Swagger
│   │   ├── Controllers/                  Auth, Fleet, Ops, Billing, Reports, Search, Lookup(Admin), UserManagement, Public, VehicleOrder
│   │   ├── Startup/                      DatabaseBootstrapper (auto DB setup for the standalone exe)
│   │   └── Properties/                   launchSettings.json, publish profile
│   ├── TransitCore.Application/          Service interfaces, DTOs, business logic (e.g. freight calculator)
│   ├── TransitCore.Domain/               Domain entities
│   ├── TransitCore.Infrastructure/       SqlDataAccess (Ado), repositories (stored-procedure calls), JWT, password hashing,
│   │                                     encryption, file storage, invoice PDF generation
│   ├── TransitCore.Tests/                xUnit tests
│   └── database/
│       ├── run-all.sql                   Runs everything below in order (SQLCMD mode)
│       ├── 01-schema/                    Tables, indexes, constraints, table-valued types
│       ├── 02-programmability/           Stored procedures
│       ├── 03-seed/                      Lookup data and demo data
│       └── README.md                     Conventions and ER diagrams
└── TransitCore.Web/                      Angular frontend
    └── src/app/
        ├── Pages/                        Login, public tracking, bulk upload, vehicle order
        ├── features/                     dashboard, fleet, ops, billing, vendors, claims, reports, admin
        ├── core/                         guards, interceptors, services
        └── shared/                       layout shell, generic data table, dialogs, charts
```

## API overview

All endpoints are versioned under `/api/v1/`. Everything except login and public tracking requires a `Bearer` JWT.

| Area | Base route | Notes |
|---|---|---|
| Auth | `/api/v1/auth` | login |
| Fleet | `/api/v1/fleet` | vehicles, vehicle types, drivers, documents, maintenance, fuel, licences |
| Ops | `/api/v1/ops` | routes, trips, shipments, consignment notes and e-way bills, expenses, proof of delivery, dispatch, vendor advances/deductions |
| Billing | `/api/v1/billing` | customers, rate cards, invoices, payments, aging, settlement, vendors and vendor bills, empty-km claims |
| Reports | `/api/v1/reports` | Admin and Manager only |
| User management | `/api/v1/usermanagement` | Admin only |
| Lookup / Lookup admin | `/api/v1/lookup`, `/api/v1/lookup-admin` | master data (admin controller is Admin only) |
| Search | `/api/v1/search` | global search |
| Public | `/api/v1/public` | anonymous shipment tracking |

Endpoints per controller (175 in total):

```mermaid
pie showData title API endpoints by area
    "Ops" : 55
    "Billing" : 39
    "Lookup admin" : 30
    "Fleet" : 26
    "Lookup" : 7
    "User management" : 7
    "Reports" : 6
    "Vehicle order" : 2
    "Auth" : 1
    "Public" : 1
    "Search" : 1
```

The full, always-current list with request/response schemas is the Swagger UI at <http://localhost:5297/swagger>. To call protected endpoints from Swagger, log in via `POST /api/v1/auth/login`, click **Authorize**, and paste the token only (without the `Bearer ` prefix).

## Database notes

- All scripts are hand-written T-SQL, with no ORM migrations. The scripts are the source of truth for the schema.
- Schemas: `auth`, `lookup`, `fleet`, `ops`, `billing`. The identity schema is named **`auth`**, not `identity`, because `IDENTITY` is a reserved T-SQL keyword.
- `INT IDENTITY` keys, named constraints, audit columns (`CreatedAt/By`, `ModifiedAt/By`) and soft delete (`IsDeleted`) on business tables.
- Passwords are stored as PBKDF2-HMACSHA256 (100,000 iterations, per-user salt); verification happens in the .NET layer.
- When a new numbered script is added, **also add it to `run-all.sql`**. Both manual runs and the standalone exe's auto-setup read their file order from it.

See [`TransitCore/database/README.md`](TransitCore/database/README.md) for conventions and ER diagrams.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Login fails or the API throws on startup about the key / signing | `Jwt:Key` is not set. Run `dotnet user-secrets set "Jwt:Key" "<32+ chars>"` in `TransitCore.Api` |
| `Cannot open database "TransitCoreDb"` or `A network-related error` | The database doesn't exist yet, LocalDB isn't installed or started (`sqllocaldb start MSSQLLocalDB`), or the connection string is wrong |
| `sqlcmd` reports it cannot open the `:r` include files | Run `run-all.sql` **from inside the `database` folder**, not from the repo root |
| `Incorrect syntax near the keyword 'identity'` | You are running an old copy of the scripts. The schema is `auth` in current versions |
| Browser shows CORS or network errors | The API isn't running, or the frontend's `apiUrl` doesn't match the API's URL/port |
| `npm start` fails after pulling | Run `npm install` again to refresh dependencies |
| Port 5297 or 4200 already in use | Stop the other process, or change the port (`applicationUrl` in `launchSettings.json`, or `ng serve --port <n>`) and update `apiUrl` to match |
| Standalone exe won't start | Check that `appsettings.Production.json` (or the environment variables) provides `Jwt:Key` and a valid connection string |

## Documentation

- **User manual:** <https://transit-user-manual.vercel.app/>
- **Database conventions and ER diagrams:** [`TransitCore/database/README.md`](TransitCore/database/README.md)
- **API reference:** Swagger UI at `/swagger` while the API is running
