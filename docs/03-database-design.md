# 3. Database Design

> Part of the [WanderGuides design documentation](README.md)

The database is **Microsoft SQL Server**. The base schema is [`db/schema.sql`](../db/schema.sql); [`server/scripts/migrate-tourist-ui.js`](../server/scripts/migrate-tourist-ui.js) adds later columns and tables to existing databases, and [`server/scripts/migrate-db-objects.js`](../server/scripts/migrate-db-objects.js) applies the views, stored procedures and triggers from `db/`. The API talks to the database with raw parameterized T-SQL through the `mssql` driver, without an ORM.

## 3.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        int Id PK
        nvarchar FullName
        nvarchar Email UK
        nvarchar PasswordHash
        nvarchar Role "tourist | guide | admin"
        nvarchar Provider "local | google"
        nvarchar ProviderId
        nvarchar Phone
        nvarchar AvatarUrl
        nvarchar Bio
        bit IsActive
        datetime2 CreatedAt
        datetime2 UpdatedAt
    }
    GUIDES {
        int Id PK
        int UserID FK,UK
        nvarchar FullName
        nvarchar Email UK
        nvarchar Phone
        nvarchar City
        nvarchar Bio
        nvarchar Specialties
        nvarchar Languages
        decimal RatePerDay
        decimal HourlyRate
        decimal DailyRate
        decimal Rating
        int TotalReviews
        bit IsVerified
        bit IsActive
    }
    TOURIST_PROFILES {
        int ProfileID PK
        int UserID FK,UK
        nvarchar Bio
        nvarchar City
        nvarchar Country
        nvarchar Languages
        nvarchar TravelInterests
        nvarchar EmergencyContactName
        nvarchar EmergencyContactPhone
        bit IsNIDVerified
    }
    GUIDE_TOURS {
        int Id PK
        int GuideId FK
        nvarchar Title
        nvarchar Description
        nvarchar Location
        decimal Price
        int DurationHours
        int MaxGroupSize
        nvarchar Category
        nvarchar Difficulty
        nvarchar MeetingPoint
        nvarchar Itinerary "JSON array"
        nvarchar ImageUrl
        nvarchar Included
        nvarchar Highlights
        nvarchar Languages
        int ViewCount
        bit IsActive
    }
    BOOKINGS {
        int Id PK
        int TouristUserId FK
        int GuideId FK
        int TourId FK
        int GroupSize
        date StartDate
        date EndDate
        nvarchar Status "pending | confirmed | completed | cancelled"
        nvarchar BookingType "direct | bid_accepted"
        decimal TotalAmount
        decimal FinalPrice
        nvarchar PaymentStatus "unpaid | paid | refunded"
        nvarchar Notes
        datetime2 CreatedAt
    }
    REVIEWS {
        int Id PK
        int BookingId FK "NULL for open reviews"
        int TouristUserId FK
        int GuideId FK
        tinyint Rating "1-5"
        nvarchar Comment
        nvarchar GuideResponse
        datetime2 GuideResponseAt
        datetime2 CreatedAt
    }
    GUIDE_REVIEWS_OF_TOURISTS {
        int ReviewID PK
        int GuideID FK
        int TouristID FK
        int BookingID FK,UK
        int Rating "1-5"
        nvarchar Comment
    }
    CUSTOM_TOUR_REQUESTS {
        int RequestID PK
        int TouristID FK
        nvarchar Title
        nvarchar Destination
        date StartDate
        date EndDate
        int GroupSize
        decimal Budget
        nvarchar Description
        nvarchar Status "open | fulfilled | cancelled"
    }
    TOUR_BIDS {
        int BidID PK
        int RequestID FK
        int GuideID FK
        decimal OfferedPrice
        nvarchar ProposalMessage
        nvarchar Status "pending | accepted | rejected"
    }
    BIDS {
        int BidID PK
        int TouristID FK
        int GuideUserID FK
        decimal OfferedPrice
        date StartDate
        date EndDate
        nvarchar Message
        nvarchar Status "pending | accepted | rejected | cancelled"
        int BookingId FK
    }
    CONVERSATIONS {
        int ConversationID PK
        int TouristID FK
        int GuideID FK
        nvarchar LastMessage
        datetime2 LastMessageAt
    }
    MESSAGES {
        int MessageID PK
        int ConversationID FK
        int SenderID FK
        int ReceiverID FK
        nvarchar MessageText
        bit IsRead
        datetime2 CreatedAt
    }
    GUIDE_AVAILABILITY {
        int Id PK
        int GuideId FK
        date BlockedDate
        nvarchar Reason
    }
    TOURIST_FAVORITES {
        int Id PK
        int TouristUserId FK
        int GuideTourId FK
    }
    TOURIST_FAVORITE_GUIDES {
        int Id PK
        int TouristUserId FK
        int GuideUserId FK
    }
    TOURIST_NOTIFICATIONS {
        int Id PK
        int TouristUserId FK
        nvarchar Type
        nvarchar Title
        nvarchar Body
        nvarchar LinkUrl
        bit IsRead
    }
    GUIDE_NOTIFICATIONS {
        int Id PK
        int GuideUserId FK
        nvarchar Type
        nvarchar Title
        nvarchar Body
        nvarchar LinkUrl
        bit IsRead
    }
    GUIDE_VERIFICATION_REQUESTS {
        int Id PK
        int GuideUserId FK
        nvarchar RequestNote
        nvarchar Status "pending | approved | rejected"
        nvarchar AdminNote
        datetime2 RequestedAt
        datetime2 ReviewedAt
        int ReviewedByUserId FK
    }

    USERS ||--o| GUIDES : "has listing"
    USERS ||--o| TOURIST_PROFILES : "has profile"
    USERS ||--o{ GUIDE_TOURS : publishes
    USERS ||--o{ BOOKINGS : "books (tourist)"
    USERS ||--o{ BOOKINGS : "is booked (guide)"
    GUIDE_TOURS |o--o{ BOOKINGS : "booked as"
    BOOKINGS |o--o| REVIEWS : "reviewed in"
    USERS ||--o{ REVIEWS : "writes (tourist)"
    USERS ||--o{ REVIEWS : "receives (guide)"
    BOOKINGS ||--o| GUIDE_REVIEWS_OF_TOURISTS : "rated in"
    USERS ||--o{ CUSTOM_TOUR_REQUESTS : posts
    CUSTOM_TOUR_REQUESTS ||--o{ TOUR_BIDS : receives
    USERS ||--o{ TOUR_BIDS : "places (guide)"
    USERS ||--o{ BIDS : "offers (tourist)"
    BIDS |o--o| BOOKINGS : "becomes"
    USERS ||--o{ CONVERSATIONS : "takes part in"
    CONVERSATIONS ||--o{ MESSAGES : contains
    USERS ||--o{ MESSAGES : "sends / receives"
    USERS ||--o{ GUIDE_AVAILABILITY : "blocks dates"
    USERS ||--o{ TOURIST_FAVORITES : saves
    GUIDE_TOURS ||--o{ TOURIST_FAVORITES : "saved in"
    USERS ||--o{ TOURIST_FAVORITE_GUIDES : "saves guide"
    USERS ||--o{ TOURIST_NOTIFICATIONS : receives
    USERS ||--o{ GUIDE_NOTIFICATIONS : receives
    USERS ||--o{ GUIDE_VERIFICATION_REQUESTS : "requests / reviews"
```

> **Users and guide listings.** Every account is a row in `Users`. A guide account also has one row in `Guides`, the public directory listing with rates, city and rating. Foreign keys such as `Bookings.GuideId` and `GuideTours.GuideId` point at `Users.Id`, not `Guides.Id`; the API resolves either ID where a client may send the listing ID.

## 3.2 Relationship cardinalities

| Relationship | Cardinality | Enforced by |
| --- | --- | --- |
| User → Guide listing | 1 : 0..1 | `Guides.UserID` UNIQUE, FK to `Users` |
| User → Tourist profile | 1 : 0..1 | `TouristProfiles.UserID` UNIQUE |
| Guide (user) → Tour packages | 1 : N | `FK_GuideTours_Guide` |
| Tourist (user) → Bookings | 1 : N | `FK_Bookings_Tourist` |
| Guide (user) → Bookings | 1 : N | `FK_Bookings_Guide` |
| Tour package → Bookings | 0..1 : N | `FK_Bookings_GuideTours` (nullable `TourId` for direct bookings) |
| Booking → Review | 1 : 0..1 | `UQ_Reviews_Booking` filtered unique index (`BookingId IS NOT NULL`) |
| Booking → Guide's review of tourist | 1 : 0..1 | `UQ_GRoT_Booking` |
| Custom request → Bids | 1 : N | `FK_TourBids_Request` |
| Tourist + Guide → Conversation | 1 conversation per pair | `UQ_Conversations_Pair (TouristID, GuideID)` |
| Conversation → Messages | 1 : N | `FK_Messages_Conversation` |
| Guide → Blocked dates | 1 : N, one row per date | `UQ_GuideAvailability_Date (GuideId, BlockedDate)` |
| Tourist ↔ Tour (favourite) | M : N | `TouristFavorites`, `UQ_TouristFavorites_UserTour` |
| Tourist ↔ Guide (saved) | M : N | `TouristFavoriteGuides`, `UQ_TouristFavoriteGuides_Pair` |
| Guide → Pending verification | 1 : 0..1 pending | `UX_GuideVerificationRequests_Pending` filtered unique index |

## 3.3 Data dictionary

### Users
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Id | INT IDENTITY | No | PK | Account ID, used in JWTs and FKs |
| FullName | NVARCHAR(100) | No | | Display name |
| Email | NVARCHAR(150) | No | UNIQUE, indexed | Login email |
| PasswordHash | NVARCHAR(255) | No | | bcrypt hash |
| Role | NVARCHAR(20) | No | CHECK in (`tourist`, `guide`, `admin`), indexed | Account role |
| Provider | NVARCHAR(20) | No | default `local` | `local` or `google` |
| ProviderId | NVARCHAR(255) | Yes | UNIQUE with Provider when not null | Google `sub` |
| Phone, AvatarUrl, Bio | NVARCHAR | Yes | | Profile fields |
| IsActive | BIT | No | default 1 | Soft-disable flag |
| CreatedAt, UpdatedAt | DATETIME2 | | default `SYSUTCDATETIME()` | Audit timestamps |

### Guides
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Id | INT IDENTITY | No | PK | Listing ID |
| UserID | INT | Yes | UNIQUE, FK → Users | Linked guide account |
| Email | NVARCHAR(150) | No | UNIQUE | Listing email |
| City | NVARCHAR(100) | Yes | indexed | Used for directory filters and top cities |
| Specialties, Languages | NVARCHAR(255) | Yes | | Comma-separated tags |
| RatePerDay | DECIMAL(10,2) | No | default 0 | Legacy daily rate |
| HourlyRate, DailyRate | DECIMAL(10,2) | Yes | | Current rates in BDT; `COALESCE(DailyRate, RatePerDay)` is used for pricing |
| Rating | DECIMAL(3,2) | No | default 0 | Average review rating |
| TotalReviews | INT | No | default 0 | Review count |
| IsVerified | BIT | No | default 0 | Set by admin verification |
| IsActive | BIT | No | default 1 | Only active guides can be booked |

### GuideTours
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Id | INT IDENTITY | No | PK | Package ID |
| GuideId | INT | No | FK → Users, indexed | Owning guide |
| Title | NVARCHAR(150) | No | | Package name |
| Price | DECIMAL(10,2) | No | CHECK ≥ 0 | Fixed price in BDT |
| DurationHours | INT | No | CHECK > 0, default 8 | API limits to 1–240 |
| MaxGroupSize | INT | No | CHECK > 0, default 10 | API limits to 1–50 |
| Itinerary | NVARCHAR(MAX) | Yes | | JSON array of `{ title, details }` stops |
| ViewCount | INT | No | default 0 | Incremented on each view |
| IsActive | BIT | No | default 1, indexed | Paused packages are hidden and cannot be booked |

### Bookings
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Id | INT IDENTITY | No | PK | Booking ID |
| TouristUserId | INT | No | FK → Users, indexed | Tourist |
| GuideId | INT | No | FK → Users, indexed | Guide |
| TourId | INT | Yes | FK → GuideTours | Package, or NULL for a direct booking |
| GroupSize | INT | No | default 1 | Travellers |
| StartDate, EndDate | DATE | No | CHECK `EndDate >= StartDate` | Booked dates |
| Status | NVARCHAR(20) | No | CHECK, default `pending`, indexed | See [state machine](04-uml-diagrams.md#410-state-machine-booking-status) |
| BookingType | NVARCHAR(20) | No | CHECK in (`direct`, `bid_accepted`) | Origin |
| TotalAmount | DECIMAL(10,2) | No | | Price in BDT |
| FinalPrice | DECIMAL(10,2) | Yes | | Agreed price |
| PaymentStatus | NVARCHAR(20) | No | CHECK, default `unpaid` | Manual payment record |
| Notes | NVARCHAR(500) | Yes | | Package title and tourist notes |

### Reviews
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Id | INT IDENTITY | No | PK | Review ID |
| BookingId | INT | Yes | FK → Bookings, filtered UNIQUE | NULL for open reviews |
| TouristUserId | INT | No | FK → Users | Author |
| GuideId | INT | No | FK → Users, indexed | Reviewed guide |
| Rating | TINYINT | No | CHECK 1–5 | Stars |
| GuideResponse | NVARCHAR(1000) | Yes | | Guide's reply |

### CustomTourRequests and TourBids
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| CustomTourRequests.Budget | DECIMAL(10,2) | No | CHECK ≥ 0 | Tourist's budget |
| CustomTourRequests.Status | NVARCHAR(20) | No | CHECK in (`open`, `fulfilled`, `cancelled`), indexed | Request state |
| CustomTourRequests.Destination | NVARCHAR(100) | No | indexed | Filter for guides |
| TourBids.OfferedPrice | DECIMAL(10,2) | No | CHECK ≥ 0 | Guide's offer |
| TourBids.Status | NVARCHAR(20) | No | CHECK in (`pending`, `accepted`, `rejected`), indexed | Bid state |

### Conversations and Messages
| Column | Type | Null | Constraint / default | Description |
| --- | --- | --- | --- | --- |
| Conversations.(TouristID, GuideID) | INT, INT | No | UNIQUE pair, FKs → Users | One thread per pair |
| Conversations.LastMessage, LastMessageAt | NVARCHAR(MAX), DATETIME2 | Yes | indexed on time | Inbox preview, kept current by `trg_Messages_AfterInsert` |
| Messages.SenderID, ReceiverID | INT | No | FKs → Users, indexed | Participants |
| Messages.IsRead | BIT | No | default 0 | Read receipt |

The remaining tables (`TouristProfiles`, `TouristFavorites`, `TouristFavoriteGuides`, `TouristNotifications`, `GuideNotifications`, `GuideAvailability`, `GuideVerificationRequests`, `Bids`, `GuideReviewsOfTourists`) are shown with all columns in the ERD above.

## 3.4 Normalization

| Normal form | How the schema meets it |
| --- | --- |
| **1NF** | Every column holds a single value per row and every table has a surrogate primary key. Blocked dates are one row per date instead of a list, and favourites are junction tables instead of ID lists. |
| **2NF** | All primary keys are single-column identities, so no attribute can depend on only part of a key. |
| **3NF** | Facts about a user live only in `Users`; bookings, reviews and messages store only foreign keys and read names through joins or the `vw_BookingDetails` view. Tour details live only in `GuideTours`. |

**Deliberate exceptions**, kept for practical reasons:

- `Guides.FullName`, `Email` and `Phone` repeat `Users` columns because a directory listing can exist before it is linked to an account (`UserID` is nullable) and admins can edit listings directly.
- `Guides.Rating` and `TotalReviews` are derived values cached for sorting and filtering. They are recalculated by `trg_Reviews_AfterInsert` and the review controller.
- `Conversations.LastMessage` and `LastMessageAt` cache the newest message for the inbox, kept current by `trg_Messages_AfterInsert`.
- `Specialties`, `Languages`, `Highlights` and `Included` are free-text tag lists for display and `LIKE` search, not separately queried entities.

## 3.5 Indexes and constraints

| Table | Index | Purpose |
| --- | --- | --- |
| Users | `IX_Users_Email`, `IX_Users_Role`, `UX_Users_ProviderId` (filtered) | Login lookup, role filters, one account per Google ID |
| Guides | `IX_Guides_City`, `IX_Guides_UserID`, `IX_Guides_Email` | Directory filters and account lookup |
| GuideTours | `IX_GuideTours_Guide`, `IX_GuideTours_Active` | A guide's packages, active browse |
| Bookings | `IX_Bookings_Tourist`, `IX_Bookings_Guide`, `IX_Bookings_Status` | Per-role lists and availability checks |
| Reviews | `UQ_Reviews_Booking` (filtered), `IX_Reviews_Guide`, `IX_Reviews_Tourist` | One review per booking, rating aggregates |
| CustomTourRequests | `IX_…_Tourist`, `IX_…_Status`, `IX_…_Destination` | Marketplace filters |
| TourBids | `IX_TourBids_Request`, `IX_TourBids_Guide`, `IX_TourBids_Status` | Bid lists and counts |
| Messages | `IX_Messages_Conversation`, `IX_Messages_CreatedAt`, sender and receiver | Thread paging |
| Notifications | `(UserId, CreatedAt DESC)` on both notification tables | Newest-first feeds |
| GuideVerificationRequests | `UX_…_Pending` (filtered), `IX_…_StatusDate` | One pending request per guide, admin queue |

`CHECK` constraints guard every status enum, ratings (1–5), non-negative prices and budgets, positive durations and group sizes, and `EndDate >= StartDate` on bookings, bids and requests. Favourites and notifications use `ON DELETE CASCADE` so they disappear with their user.

## 3.6 Views, stored procedures and triggers

These objects live in [`db/views.sql`](../db/views.sql), [`db/procedures.sql`](../db/procedures.sql) and [`db/triggers.sql`](../db/triggers.sql), and are applied with `npm --prefix server run migrate:db-objects`.

| Object | Kind | What it does | Used by |
| --- | --- | --- | --- |
| `vw_BookingDetails` | View | Joins a booking with its tourist, guide and package, and computes `CancellationDeadline` and `CanCancel` (48 hours before start) | `GET /api/bookings` |
| `vw_GuideDirectory` | View | Guide listings joined with their account, with `EffectiveDailyRate = COALESCE(DailyRate, RatePerDay)` | Ad-hoc queries and demos (the API uses its own query) |
| `vw_OpenCustomRequests` | View | Custom tour requests with tourist name, pending bid count and total bid count | Ad-hoc queries and demos (the API uses its own query) |
| `vw_GuideEarnings` | View | Bookings and earnings per guide | Admin analytics |
| `vw_MonthlyRevenue` | View | Revenue per month with min, max and average | Admin analytics |
| `sp_SubmitReview` | Procedure | Checks a completed booking, inserts the review and updates the guide rating in one transaction | DB-level twin of `createReview` |
| `sp_AcceptBid` | Procedure | Fulfils the request, accepts one bid, rejects the rest and inserts a confirmed booking in one transaction | DB-level twin of `acceptBid` |
| `sp_CreateBooking` | Procedure | Checks blocked dates and overlaps and inserts a booking in a `SERIALIZABLE` transaction | DB-level twin of `createBooking` |
| `sp_CancelTourRequest` | Procedure | Cancels a request and rejects its pending bids in one transaction | DB-level twin of `cancelRequest` |
| `trg_Reviews_AfterInsert` | Trigger | Recalculates `Guides.Rating` and `TotalReviews` | Every review insert |
| `trg_Messages_AfterInsert` | Trigger | Updates the conversation's last message | Every chat message |
| `trg_Bookings_AfterUpdate_Notify` | Trigger | Inserts a tourist notification when a booking becomes confirmed, cancelled or completed | Every status change |
| `trg_Bookings_AfterInsert_NotifyGuide` | Trigger | Inserts a guide notification for a new booking | Every booking insert |

Because these tables have `AFTER` triggers, the API inserts with `OUTPUT … INTO @table` and then selects from the table variable, which SQL Server requires when a trigger is present.
