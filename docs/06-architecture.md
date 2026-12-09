# 6. System Architecture

> Part of the [WanderGuides design documentation](README.md)

## 6.1 Architectural style

WanderGuides is a **client–server** application with a **layered** backend. The React single-page app talks to an Express REST API over HTTP and to a Socket.IO server over WebSocket. Both run in the same Node.js process and share one SQL Server connection pool.

```mermaid
flowchart TB
    subgraph Presentation["Presentation layer (client/)"]
        PG[Pages<br/>Landing, Explore, BrowseTours, Bookings, dashboards]
        CM[Components<br/>Navbar, ProtectedLayout, MessagesInbox, Reveal]
        CTX[AuthContext and demoAuth<br/>token in sessionStorage]
    end
    subgraph API["API layer (server/routes, middleware)"]
        RT[14 Express routers under /api]
        MW[auth · requireRole · validate · errorHandler]
        SK[Socket.IO server<br/>JWT handshake]
    end
    subgraph Logic["Business layer (server/controllers, utils)"]
        CT[Controllers<br/>rules, transactions, notifications]
    end
    subgraph Data["Data layer"]
        POOL[db.js mssql pool]
        SQL[(SQL Server<br/>18 tables · 5 views · 4 procedures · 4 triggers)]
    end

    PG --> CM
    PG --> CTX
    CTX -- "fetch /api + Bearer JWT" --> RT
    CM -- "socket.io-client" --> SK
    RT --> MW --> CT
    SK --> POOL
    CT --> POOL --> SQL
```

| Layer | Responsibility | Key files |
| --- | --- | --- |
| Presentation | Routing by role, pages, forms, chat UI | `client/src/App.jsx`, `pages/`, `components/` |
| API | URL mapping, authentication, role checks, validation, error format | `server/routes/`, `server/middleware/` |
| Business | Booking rules, pricing, transactions, notifications | `server/controllers/`, `server/utils/` |
| Data | Connection pool, parameterized queries, SQL objects | `server/config/db.js`, `db/*.sql` |

## 6.2 Component diagram

```mermaid
flowchart LR
    subgraph Browser["Browser: React SPA"]
        APP[App.jsx<br/>role-aware routes]
        AUTH[AuthContext]
        NAV[Navbar<br/>notifications]
        MSG[MessagesInbox]
        PAGES[Pages]
    end

    subgraph Node["Node.js process"]
        EXP[Express app]
        subgraph Routers
            R1[auth]
            R2[guides · guide · guide-availability]
            R3[bookings · bids]
            R4[custom-tours]
            R5[reviews · guide-verifications]
            R6[tourist · tourist-profile]
            R7[chat]
            R8[analytics]
        end
        IO[Socket.IO]
        DBC[db.js pool]
    end

    SQLS[(SQL Server)]
    GOOG[[Google userinfo API]]

    APP --> AUTH
    APP --> PAGES
    PAGES -- REST --> EXP
    NAV -- WebSocket --> IO
    MSG -- WebSocket --> IO
    EXP --> Routers
    R1 --> GOOG
    Routers --> DBC
    R3 -. emit .-> IO
    R4 -. emit .-> IO
    IO --> DBC
    DBC --> SQLS
```

## 6.3 Deployment diagram

```mermaid
flowchart LR
    subgraph Client["User device"]
        BR[Web browser]
    end

    subgraph Host["Application server"]
        STATIC[Static files<br/>client/dist]
        NODE[Node.js 22+<br/>server.js on PORT<br/>REST + Socket.IO]
    end

    subgraph DBH["Database server"]
        MSSQL[(SQL Server<br/>TouristGuide)]
    end

    G[[Google OAuth]]

    BR -- "HTTPS" --> STATIC
    BR -- "HTTPS /api, WSS /socket.io" --> NODE
    NODE -- "TDS 1433" --> MSSQL
    NODE -- "HTTPS" --> G
    BR -- "HTTPS" --> G
```

In development, Vite serves the SPA on port 5173 and proxies `/api` and `/socket.io` to the API on port 5050, so the browser sees one origin. In production, `CLIENT_ORIGIN` must list the HTTPS origin of the frontend.

## 6.4 CI/CD pipeline

```mermaid
flowchart LR
    P([push / pull request /<br/>workflow_dispatch]) --> C1
    P --> C2
    P --> C3
    subgraph CI
        C1[client<br/>npm ci · vite build<br/>upload dist artifact]
        C2[server<br/>node --check · node --test<br/>Node 22 and 24 matrix]
        C3[database<br/>SQL Server 2022 container<br/>schema · migrations · seed · checks]
    end
    C1 --> GATE{push to main and<br/>DEPLOY_ENABLED = true?}
    C2 --> GATE
    C3 --> GATE
    GATE -- no --> SKIP[deploy skipped]
    GATE -- yes --> CD
    subgraph CD["CD (environment: production)"]
        D1[download dist artifact]
        D2[package release]
        D3[scp over SSH]
        D4[npm ci --omit=dev · migrate · restart]
    end
    D1 --> D2 --> D3 --> D4
```

| Design choice | Why |
| --- | --- |
| `concurrency` with `cancel-in-progress` | A new push to the same branch cancels the outdated run. |
| `permissions: contents: read` | The workflow token can only read the repository. |
| Node version **matrix** | Tests run on Node 22 and 24, the maintained LTS lines. |
| SQL Server **service container** | The real `schema.sql`, migrations, views, procedures, triggers and seed run on every change, so a broken SQL script fails CI instead of a demo. |
| Artifact reuse | The deploy job ships the exact bundle that CI built. |
| Gated deploy | `needs:` all CI jobs, runs only on `main` pushes, and only when the `DEPLOY_ENABLED` repository variable is `true`. |
| Secrets handling | Host and user are repository variables; the SSH key is a secret written to a temp file and removed in an `always()` step. |

## 6.5 Security design

| Threat | Control | Where |
| --- | --- | --- |
| Stolen passwords | bcrypt hashes (cost 10); passwords never returned | `authController`, `touristProfileController` |
| Forged identity | JWT signed with `JWT_SECRET`, verified on every protected route and socket connection | `middleware/auth.js`, `utils/socket.js` |
| Weak production config | Start-up refuses short secrets, short admin password, non-HTTPS origins, missing DB settings | `server.js` |
| Privilege escalation | `requireRole(...)` on routes; ownership checks in controllers (own bookings, own requests, own tours) | `middleware/role.js`, controllers |
| SQL injection | All values passed as `mssql` parameters | `config/db.js` |
| Invalid input | Zod schemas with `.strict()` reject unknown fields; numeric and date ranges checked | `middleware/validate.js` |
| Cross-origin abuse | CORS limited to `CLIENT_ORIGIN`, also on Socket.IO | `server.js`, `utils/socket.js` |
| Clickjacking, MIME sniffing | `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` | `server.js` |
| Double booking, race conditions | `SERIALIZABLE` transaction with range locks; conditional `UPDATE … WHERE Status = …` | `bookingController`, `customTourController` |
| Information leakage | 5xx messages replaced with "Internal server error" in production | `middleware/errorHandler.js` |
| Sensitive documents | Verification requests take a text note only; the UI asks guides not to enter ID numbers | `guideVerificationController`, README |

## 6.6 RBAC matrix

| Capability | Guest | Tourist | Guide | Admin |
| --- | :---: | :---: | :---: | :---: |
| Explore guides, browse tours, read reviews | ✅ | ✅ | ✅ | ✅ |
| Create booking, custom request, saved items | | ✅ | | |
| Cancel own booking | | ✅ | pending only | |
| Confirm / complete booking | | | ✅ own | |
| Mark booking paid | | | ✅ own | ✅ |
| Refund booking | | | | ✅ |
| List bookings | | own | own | all |
| Browse open custom requests | | | ✅ | ✅ |
| Bid on custom request | | | ✅ | |
| Accept / decline bid, cancel request | | ✅ own | | |
| Manage tour packages, calendar, own listing | | | ✅ | |
| Create / edit guide directory entries | | | ✅ | ✅ |
| Delete guide directory entries | | | | ✅ |
| Chat | | ✅ | ✅ | |
| Write review | | ✅ | | |
| Reply to review | | | ✅ own | |
| Request verification | | | ✅ | |
| Review verification, analytics | | | | ✅ |
