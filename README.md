<div align="center">

<img src="docs/screenshots/hero.png" alt="WanderGuides: Explore the World with a Local Expert" width="100%" />

# WanderGuides

**Hire a local tourist guide, book a tour package or post a custom trip and let guides bid on it.**

A full-stack tourist guide hiring platform, focused on Bangladesh, with prices in BDT (৳).
Tourists find guides and tour packages in cities such as Dhaka, Sylhet, Cox's Bazar and Chattogram,
book a date, chat in real time and leave reviews. Guides manage their tours, calendar and bookings.

<p>
  <img src="https://img.shields.io/badge/React-18-022C22?style=for-the-badge&logo=react&logoColor=6EE7B7" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5-022C22?style=for-the-badge&logo=vite&logoColor=6EE7B7" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-022C22?style=for-the-badge&logo=tailwindcss&logoColor=6EE7B7" alt="Tailwind CSS 3" />
  <img src="https://img.shields.io/badge/Socket.IO-4-022C22?style=for-the-badge&logo=socketdotio&logoColor=6EE7B7" alt="Socket.IO 4" />
  <br />
  <img src="https://img.shields.io/badge/Node.js-Express_4-065F46?style=for-the-badge&logo=nodedotjs&logoColor=ECFDF5" alt="Node.js and Express 4" />
  <img src="https://img.shields.io/badge/SQL_Server-T--SQL-065F46?style=for-the-badge&logo=microsoftsqlserver&logoColor=ECFDF5" alt="Microsoft SQL Server" />
  <img src="https://img.shields.io/badge/JWT-Auth-065F46?style=for-the-badge&logo=jsonwebtokens&logoColor=ECFDF5" alt="JWT auth" />
  <img src="https://img.shields.io/badge/Zod-4-065F46?style=for-the-badge&logo=zod&logoColor=ECFDF5" alt="Zod 4" />
</p>

<p>
  <a href="https://github.com/mubasshirahin/WanderGuides/actions/workflows/ci-cd.yml"><img src="https://img.shields.io/github/actions/workflow/status/mubasshirahin/WanderGuides/ci-cd.yml?branch=main&label=CI%2FCD&style=flat-square" alt="CI/CD status" /></a>
  <img src="https://img.shields.io/github/last-commit/mubasshirahin/WanderGuides?style=flat-square" alt="Last commit" />
  <img src="https://img.shields.io/github/repo-size/mubasshirahin/WanderGuides?style=flat-square" alt="Repo size" />
</p>

[About](#about) · [Features](#features) · [Database concepts](#database-concepts) · [Screenshots](#screenshots) · [Design docs](#design-documentation) · [Tech stack](#tech-stack) · [Getting started](#getting-started) · [API](#api-overview) · [CI/CD](#cicd)

</div>

---

## About

Travellers in Bangladesh, both visitors from abroad and people exploring their own country, usually find guides through word of mouth, hotel desks or social media posts. Prices are unclear, there is no shared calendar, and there is no record of who is reliable.

**WanderGuides** puts this in one place. Guides publish a profile with daily and hourly rates and list tour packages with an itinerary, meeting point and group size. Tourists browse, check a date against the guide's calendar, book, and message the guide directly. When nothing fits, a tourist posts a custom tour request with a budget and guides send competing bids.

### Who it's for

| | Tourist | Guide | Admin |
| --- | --- | --- | --- |
| **Who** | Local and international travellers | Local guides who run tours | Platform operator |
| **Sign-up** | Email and password, or Google | Email and password, or Google | Set by `ADMIN_EMAIL` / `ADMIN_PASSWORD` on the server |
| **Can do** | Browse, book, save, post custom tours, accept bids, chat, review | Publish tours, block dates, confirm bookings, bid, reply to reviews | Manage the guide directory, approve verifications, view analytics, refund |

> [!IMPORTANT]
> **Each email belongs to one role.** An address registered as a tourist cannot sign in as a guide, and the other way round; the server returns a clear "sign in as Tourist/Guide instead" message. The admin account cannot be registered or used with Google sign-in. It only exists through the server's environment variables.

### Coverage

Prices are shown in Bangladeshi taka and the demo data covers **Dhaka, Sylhet, Cox's Bazar and Chattogram**. The code does not restrict cities, so guides can list any location.

## Features

<table>
<tr>
<td width="50%" valign="top">

### For tourists
- **Explore guides** by location, keyword, price and rating, sorted by rating, price, reviews or newest
- **Browse tour packages** with itinerary, meeting point, highlights and a date availability check
- **Book a guide or a package**; the total is the package price or daily rate × days
- **Custom tour requests** with destination, dates, group size and budget; compare guide bids and accept one
- **Saved tours and saved guides**, a trip dashboard and in-app notifications
- **Cancel** pending or confirmed bookings up to **48 hours** before the start date

</td>
<td width="50%" valign="top">

### For guides
- **Guide dashboard** with pending and completed bookings, earnings (paid and unpaid) and expected value
- **Tour packages**: create, edit, pause or delete, with view counts and booking responses
- **Availability calendar** to block dates; blocked dates cannot be booked
- **Booking workflow**: confirm or decline pending bookings, mark confirmed tours completed, record payment
- **Bid** on open custom tour requests from the marketplace
- **Reply to reviews** and request profile verification

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Trust and safety
- **Role-based access** for tourists, guides and admins on every protected route
- **Guide verification** requests reviewed by an admin, with a required note on rejection
- **Double-booking prevention**: a `SERIALIZABLE` transaction checks blocked dates and overlapping bookings before insert
- **Reviews** linked to completed bookings, plus open reviews from the explore page
- **JWT auth** (7-day tokens), bcrypt password hashes, Zod request validation, CORS allow-list and security headers
- **Production start-up checks** refuse a weak `JWT_SECRET`, a short admin password or a non-HTTPS origin

</td>
<td width="50%" valign="top">

### Experience
- **Real-time chat** over Socket.IO with JWT-authenticated sockets and live notifications
- **Dark landing page** with scroll-reveal sections, top cities and top-rated guides
- **Manual payment tracking**: `unpaid → paid → refunded`, recorded by the guide and admin (no online payment)
- **Admin analytics**: guide booking summary, city × specialty matrix and monthly revenue
- **SQL Server views, stored procedures and triggers** for booking details, rating updates and notifications

</td>
</tr>
</table>

## Database concepts

WanderGuides was built as a **database course project** on Microsoft SQL Server, written as raw T-SQL with no ORM. The concepts below are used in the running application, not only in demo scripts. [**Database concepts in practice**](docs/09-database-concepts.md) shows each one with the real SQL.

| Concept | Where it is used |
| --- | --- |
| **Transactions** (`BEGIN` / `COMMIT` / `ROLLBACK`) | Booking creation, bid acceptance (4 changes at once), request cancellation and reviews run all-or-nothing |
| **Isolation and locking** | Booking creation uses `SERIALIZABLE` with `UPDLOCK, HOLDLOCK` range locks, so two tourists cannot book the same guide for the same day |
| **Optimistic concurrency** | Conditional `UPDATE … WHERE Status = 'pending'` plus a row-count check; a lost race returns `409` |
| **Stored procedures** | `sp_CreateBooking`, `sp_AcceptBid`, `sp_SubmitReview`, `sp_CancelTourRequest` with `TRY…CATCH` and `THROW` |
| **Triggers** | Recalculate guide rating, update the inbox preview, notify tourists and guides using `inserted` / `deleted` |
| **Views** | `vw_BookingDetails` (self-join on `Users`, computed 48-hour cancel deadline), `vw_GuideEarnings`, `vw_MonthlyRevenue`, … |
| **Joins** | `INNER`, `LEFT`, self-join, `FULL JOIN` and `CROSS JOIN` + `CROSS APPLY STRING_SPLIT` in admin analytics |
| **Aggregation** | `GROUP BY … HAVING` for top cities; `SUM(CASE …)`, `MIN/MAX/AVG` per month |
| **Subqueries** | Correlated bid counts; `NOT EXISTS` to hide guides who are busy on a date |
| **Constraints and indexes** | PK, FK, `CHECK` on every status enum, `UNIQUE`, and **filtered unique indexes** (one review per booking, one pending verification per guide) |
| **Pagination** | `OFFSET … FETCH NEXT` on list endpoints; keyset paging for chat history |
| **Security** | Every query is parameterized through the `mssql` driver |

```mermaid
sequenceDiagram
    participant A as Tourist A
    participant DB as SQL Server
    participant B as Tourist B
    A->>DB: BEGIN TRAN (SERIALIZABLE)<br/>SELECT … WITH (UPDLOCK, HOLDLOCK)
    B->>DB: BEGIN TRAN<br/>SELECT … WITH (UPDLOCK, HOLDLOCK)
    Note over B,DB: B waits for A's range lock
    A->>DB: INSERT booking · COMMIT
    DB-->>B: overlap found
    B->>DB: ROLLBACK → 409 already booked
```

Live demo scripts for SSMS: [`db/transaction_demo.sql`](db/transaction_demo.sql) (COMMIT and ROLLBACK) and [`db/procedure_demo.sql`](db/procedure_demo.sql) (procedure → view → trigger).

## Screenshots

<div align="center">
<table>
<tr>
<td><img src="docs/screenshots/hero.png" alt="Landing page hero" /></td>
<td><img src="docs/screenshots/how-it-works.png" alt="How it works section" /></td>
</tr>
<tr>
<td align="center"><sub><b>Landing</b>: find a local expert</sub></td>
<td align="center"><sub><b>How it works</b>: search, choose, book, explore</sub></td>
</tr>
</table>
</div>

## Design documentation

The [`docs/`](docs/README.md) folder holds the full software engineering documentation. Every diagram is written in Mermaid, so GitHub renders it inline, and each one is based on the real code and SQL.

| | Document | Highlights |
| --- | --- | --- |
| 📋 | [Requirements (SRS)](docs/01-requirements.md) | 30 functional and 10 non-functional requirements, 16 business rules |
| 🎭 | [Use cases](docs/02-use-cases.md) | Use case diagram, detailed specifications, user stories |
| 🗄️ | [Database design](docs/03-database-design.md) | **ERD** of 18 tables, data dictionary, 3NF normalization, views, procedures, triggers |
| 🧩 | [UML diagrams](docs/04-uml-diagrams.md) | **Class**, **sequence** (×5), **activity** (×2), **state machine** (×5) |
| 🔀 | [Data flow diagrams](docs/05-data-flow-diagrams.md) | DFD Level 0, 1 and 2 |
| 🏗️ | [Architecture](docs/06-architecture.md) | Layered architecture, **component** and **deployment** diagrams, CI/CD, security, RBAC |
| 🔌 | [API reference](docs/07-api-reference.md) | 79 REST endpoints and 10 Socket.IO events, with roles and error codes |
| 🧪 | [Testing and plan](docs/08-testing-and-project-plan.md) | Test cases, traceability matrix, **Gantt chart** |
| 🛢️ | [Database concepts](docs/09-database-concepts.md) | Transactions, isolation and locking, procedures, triggers, views, joins, constraints, with real SQL |

<details>
<summary><b>Preview: Entity Relationship Diagram</b></summary>

```mermaid
erDiagram
    USERS ||--o| GUIDES : "has listing"
    USERS ||--o| TOURIST_PROFILES : "has profile"
    USERS ||--o{ GUIDE_TOURS : "publishes"
    USERS ||--o{ BOOKINGS : "books / guides"
    GUIDE_TOURS |o--o{ BOOKINGS : "booked as"
    BOOKINGS |o--o{ REVIEWS : "reviewed in"
    USERS ||--o{ REVIEWS : "writes / receives"
    USERS ||--o{ CUSTOM_TOUR_REQUESTS : posts
    CUSTOM_TOUR_REQUESTS ||--o{ TOUR_BIDS : receives
    USERS ||--o{ TOUR_BIDS : "bids"
    USERS ||--o{ CONVERSATIONS : "takes part in"
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS ||--o{ GUIDE_AVAILABILITY : "blocks dates"
    USERS ||--o{ GUIDE_VERIFICATION_REQUESTS : requests
```

See the [full ERD with every attribute →](docs/03-database-design.md)

</details>

<details>
<summary><b>Preview: booking sequence</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor T as Tourist
    participant UI as React SPA
    participant API as Express API
    participant DB as SQL Server
    T->>UI: Pick a tour and date
    UI->>API: POST /api/bookings (JWT)
    API->>API: Zod validation, role = tourist
    API->>DB: BEGIN TRAN (SERIALIZABLE)
    API->>DB: blocked dates? overlapping pending/confirmed?
    alt date taken
        API->>DB: ROLLBACK
        API-->>UI: 409 Conflict
    else free
        API->>DB: INSERT Bookings (pending) and COMMIT
        DB-->>DB: trigger notifies guide
        API-->>UI: 201 booking
    end
```

</details>

## Tech stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 18, React Router 6, Vite 5, Tailwind CSS 3 |
| **UI** | Lucide icons, Sora / Inter / JetBrains Mono fonts, custom scroll-reveal |
| **Real-time** | Socket.IO 4 (server and client) |
| **Backend** | Node.js, Express 4 (ES modules), Zod 4 validation |
| **Database** | Microsoft SQL Server via `mssql` (raw parameterized T-SQL, no ORM) |
| **Auth** | JWT (`jsonwebtoken`), bcrypt, Google sign-in (`@react-oauth/google`) |
| **Testing** | Node's built-in test runner (`node --test`) |
| **DevOps** | GitHub Actions CI/CD with a SQL Server service container |

## Architecture

```mermaid
flowchart LR
    U([Tourist / Guide / Admin]) --> FE

    subgraph Client
      FE[React 18 SPA<br/>Vite · Tailwind]
    end

    subgraph Server
      API[Express REST API<br/>JWT · RBAC · Zod]
      WS[Socket.IO<br/>chat and notifications]
      DB[(SQL Server<br/>tables · views · procs · triggers)]
    end

    G[[Google OAuth]]

    FE -- "fetch /api" --> API
    FE <-- "WebSocket" --> WS
    FE -- "access token" --> G
    API -- "userinfo" --> G
    API --> DB
    WS --> DB
```

## Getting started

### Prerequisites
- [Node.js](https://nodejs.org/) 22 or later
- Microsoft SQL Server (Express or Developer edition is fine) with a database named `TouristGuide`
- *(Optional)* A Google OAuth **Web application client ID**, to enable Google sign-in

### 1. Clone and install

```bash
git clone https://github.com/mubasshirahin/WanderGuides.git
cd WanderGuides
npm install --prefix server
npm install --prefix client
```

### 2. Configure the environment

```powershell
Copy-Item server/.env.example server/.env
Copy-Item client/.env.example client/.env
```

In `server/.env`, set your SQL Server connection (`DB_SERVER`, `DB_USER`, `DB_PASSWORD`, or `DB_USE_WINDOWS_AUTH=true`), a `JWT_SECRET` of at least 32 characters and the admin login (`ADMIN_EMAIL`, `ADMIN_PASSWORD`). Put your Google client ID in `client/.env` to enable Google sign-in.

### 3. Create the database

Run `db/schema.sql` against the `TouristGuide` database, then:

```bash
npm --prefix server run migrate:ui          # extra columns and tables
npm --prefix server run migrate:db-objects  # views, stored procedures, triggers
npm --prefix server run seed                # demo guides, tours, tourists
```

### 4. Start the app

```bash
npm run dev                    # API on http://localhost:5050
npm --prefix client run dev    # SPA on http://localhost:5173
```

Vite proxies `/api` and `/socket.io` to the API, so open http://localhost:5173.

### Demo accounts

The seed script creates four guides, each with a listing and a tour package, and two tourists. Every demo account uses the password `password`.

| Role | Email | Notes |
| --- | --- | --- |
| Guide | `amina.demo@example.com` | Dhaka, Old Dhaka Heritage & Food Walk |
| Guide | `nusrat.demo@example.com` | Sylhet, Tea Gardens & Ratargul |
| Guide | `shafiq.demo@example.com` | Cox's Bazar, Coast & Fishing Villages |
| Guide | `tanvir.demo@example.com` | Chattogram, City & Hill Views |
| Tourist | `rafi.demo@example.com` | Local traveller with a completed, reviewed booking |
| Tourist | `emma.demo@example.com` | International visitor with a completed and an upcoming booking |
| Admin | value of `ADMIN_EMAIL` | Password is `ADMIN_PASSWORD` from `server/.env` |

Choose the matching role on the login page. The seed script is safe to run again: it reuses existing users and listings instead of duplicating them. The demo credentials are for local development only.

### Useful commands

```bash
# Run the backend unit tests
npm --prefix server test

# Build the frontend for production
npm --prefix client run build

# Re-apply views, procedures and triggers after editing db/*.sql
npm --prefix server run migrate:db-objects
```

<details>
<summary><b>Environment files explained</b></summary>

| File | Used by | Purpose |
| --- | --- | --- |
| `server/.env` | Express API | Port, SQL Server connection, `JWT_SECRET`, admin login, `CLIENT_ORIGIN` |
| `client/.env` | Vite | `VITE_GOOGLE_CLIENT_ID` for Google sign-in |

</details>

## Project structure

```text
WanderGuides/
├── client/                    # React 18 SPA (Vite + Tailwind)
│   └── src/
│       ├── components/        # Navbar, ProtectedLayout, MessagesInbox, Reveal, ...
│       ├── pages/             # Landing, Explore, BrowseTours, Bookings, dashboards, ...
│       ├── lib/               # Auth context, auth API helpers, chat socket
│       └── hooks/
├── server/                    # Express API
│   ├── config/db.js           # mssql connection pool
│   ├── middleware/            # auth (JWT), role (RBAC), validate (Zod), errorHandler
│   ├── routes/                # 14 routers mounted under /api
│   ├── controllers/           # business rules and SQL
│   ├── utils/                 # Socket.IO server, AppError, notifications
│   ├── scripts/               # seed and migration scripts
│   └── test/                  # node --test unit tests
├── db/                        # schema, views, procedures, triggers, demos
├── docs/                      # SRS, ERD, UML, DFD, architecture, API docs
│   └── screenshots/
└── .github/workflows/         # CI/CD pipeline
```

## API overview

All endpoints are under `/api`. Routes marked 🔒 need a JWT bearer token. The [full API reference](docs/07-api-reference.md) lists the role, parameters and error codes for every endpoint.

<details>
<summary><b>Show endpoints</b></summary>

| Area | Method and endpoint |
| --- | --- |
| **Auth** | `POST /auth/register` · `POST /auth/login` · `POST /auth/google` · 🔒 `GET /auth/me` · `GET /auth/health` |
| **Guides (public)** | `GET /guides` · `GET /guides/explore` · `GET /guides/top-rated` · `GET /guides/{id}` · `GET /guides/{id}/reviews` |
| **Tours (public)** | `GET /guides/tours/browse` · `GET /guides/tours/{id}/availability` · `POST /guides/tours/{id}/view` |
| **Guide directory** | 🔒 `POST /guides` · 🔒 `PATCH /guides/{id}` · 🔒 `PUT /guides/profile` · 🔒 `DELETE /guides/{id}` |
| **Guide workspace** | 🔒 `GET /guide/dashboard` · 🔒 `GET/POST /guide/tours…` · 🔒 `PUT /guide/tours/{id}/toggle` · 🔒 `GET /guide/custom-requests` |
| **Availability** | 🔒 `GET /guide-availability` · 🔒 `POST /guide-availability/block` · 🔒 `DELETE /guide-availability/unblock/{date}` |
| **Bookings** | 🔒 `GET /bookings` · 🔒 `POST /bookings` · 🔒 `PATCH /bookings/{id}` · 🔒 `PATCH /bookings/{id}/payment-status` |
| **Custom tours** | 🔒 `POST /custom-tours` · 🔒 `GET /custom-tours` · 🔒 `POST /custom-tours/{id}/bids` · 🔒 `PUT /custom-tours/bids/{id}/accept` |
| **Tourist** | 🔒 `GET /tourist/dashboard` · 🔒 `PUT/DELETE /tourist/favorites/{tourId}` · 🔒 `PUT/DELETE /tourist/saved-guides/{id}` |
| **Reviews** | 🔒 `POST /reviews` · 🔒 `POST /reviews/guide` · 🔒 `PUT /reviews/{id}/response` · `GET /reviews/user/{id}` |
| **Chat** | 🔒 `GET /chat/conversations` · 🔒 `GET /chat/messages/{id}` · 🔒 `POST /chat/conversations/start` · socket `send_message` |
| **Verification** | 🔒 `POST /guide-verifications` · 🔒 `GET /guide-verifications` · 🔒 `PUT /guide-verifications/{id}/review` |
| **Analytics (admin)** | 🔒 `GET /analytics/guide-booking-summary` · `/user-guide-match` · `/city-specialty-matrix` · `/monthly-revenue` |

</details>

## CI/CD

The [**CI/CD workflow**](.github/workflows/ci-cd.yml) runs on GitHub Actions:

```mermaid
flowchart LR
    P([push / pull request]) --> FE[Client<br/>Vite build]
    P --> BE[Server<br/>unit tests · Node 22 / 24]
    P --> DB[Database<br/>SQL Server 2022 container<br/>schema · migrations · seed]
    FE --> G{main branch and<br/>DEPLOY_ENABLED?}
    BE --> G
    DB --> G
    G -- yes --> D[Deploy over SSH<br/>migrate · restart API]
    G -- no --> S[Skip deploy]
```

| Stage | Runs on | What it does |
| --- | --- | --- |
| **CI: client** | Every push and pull request | Installs with `npm ci`, builds the React app and uploads `client/dist` as an artifact |
| **CI: server** | Every push and pull request | Syntax-checks every server file and runs the `node --test` suite on a Node 22 / 24 matrix |
| **CI: database** | Every push and pull request | Starts SQL Server 2022 as a service container, applies `db/schema.sql`, both migrations and the seed, then checks the demo rows exist |
| **CD: deploy** | `main`, after all CI jobs pass | Reuses the CI client bundle, uploads a release over SSH, installs production dependencies, runs migrations and restarts the API |

Deployment is controlled by repository settings, not code. It runs only when the repository variable `DEPLOY_ENABLED` is `true`, using the `DEPLOY_USER` and `DEPLOY_HOST` variables (plus an optional `DEPLOY_PATH`) and the `SSH_PRIVATE_KEY` secret. The SSH key is written to a temporary file and always removed at the end of the job, and the server process is restarted with `pm2`.

> [!NOTE]
> No production server is configured yet, so `DEPLOY_ENABLED` is off and the deploy stage is skipped. CI still runs on every change.

## Authors

<table>
<tr>
<td align="center" width="160">
<a href="https://github.com/mubasshirahin">
<img src="https://github.com/mubasshirahin.png" width="90" alt="Mubasshir Ahin" /><br />
<sub><b>Mubasshir Ahin</b></sub>
</a>
</td>
<td align="center" width="160">
<a href="https://github.com/AmitDey108">
<img src="https://github.com/AmitDey108.png" width="90" alt="Amit Dey" /><br />
<sub><b>Amit Dey</b></sub>
</a>
</td>
<td align="center" width="160">
<a href="https://github.com/CodeWizard973">
<img src="https://github.com/CodeWizard973.png" width="90" alt="Raiyan Yousuf Sami" /><br />
<sub><b>Raiyan Yousuf Sami</b></sub>
</a>
</td>
<td align="center" width="160">
<a href="https://github.com/mdalamin39">
<img src="https://github.com/mdalamin39.png" width="90" alt="Md Al Amin" /><br />
<sub><b>Md Al Amin</b></sub>
</a>
</td>
</tr>
</table>

<div align="center">

If you find this project useful, consider giving it a ⭐

</div>
