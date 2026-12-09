# 9. Database Concepts in Practice

> Part of the [WanderGuides design documentation](README.md)

WanderGuides was built as a **database course project**. This page lists each database concept the project uses, where it appears in the code, and a short excerpt of the real SQL. Every excerpt comes from this repository.

| # | Concept | Where |
| --- | --- | --- |
| 9.1 | [Transactions (ACID, COMMIT / ROLLBACK)](#91-transactions) | `bookingController.js`, `customTourController.js`, `reviewController.js`, `db/procedures.sql`, `db/transaction_demo.sql` |
| 9.2 | [Isolation levels and locking](#92-isolation-levels-and-locking) | `bookingController.js`, `customTourController.js`, `db/procedures.sql` |
| 9.3 | [Optimistic concurrency with conditional updates](#93-optimistic-concurrency-with-conditional-updates) | `bookingController.js`, `customTourController.js` |
| 9.4 | [Stored procedures](#94-stored-procedures) | `db/procedures.sql`, `db/procedure_demo.sql` |
| 9.5 | [Triggers](#95-triggers) | `db/triggers.sql` |
| 9.6 | [Views](#96-views) | `db/views.sql` |
| 9.7 | [Joins (INNER, LEFT, FULL, CROSS, CROSS APPLY)](#97-joins) | controllers, `analyticsController.js`, `db/views.sql` |
| 9.8 | [Aggregation, GROUP BY and HAVING](#98-aggregation-group-by-and-having) | `guideController.js`, `db/views.sql`, `db/triggers.sql` |
| 9.9 | [Subqueries and EXISTS](#99-subqueries-and-exists) | `db/views.sql`, `guideController.js`, `db/procedures.sql` |
| 9.10 | [Pagination with OFFSET / FETCH](#910-pagination-with-offset--fetch) | `guideController.js`, `chatController.js`, `customTourController.js`, `reviewController.js` |
| 9.11 | [Integrity constraints](#911-integrity-constraints) | `db/schema.sql` |
| 9.12 | [Indexes](#912-indexes) | `db/schema.sql`, `server/scripts/migrate-tourist-ui.js` |
| 9.13 | [Normalization](#913-normalization) | [3.4](03-database-design.md#34-normalization) |
| 9.14 | [Parameterized queries (SQL injection defence)](#914-parameterized-queries) | `server/config/db.js` |
| 9.15 | [Idempotent migrations](#915-idempotent-migrations) | `server/scripts/migrate-*.js`, `db/migrate-open-reviews.sql` |

## 9.1 Transactions

A transaction groups several statements so that **either all of them are saved or none are** (atomicity). WanderGuides uses transactions wherever one user action touches more than one row or table.

| Action | Statements inside one transaction | Code |
| --- | --- | --- |
| Create a booking | check blocked dates → check overlapping bookings → `INSERT` booking | `bookingController.createBooking` |
| Accept a custom-tour bid | request → `fulfilled`, bid → `accepted`, other bids → `rejected`, `INSERT` confirmed booking | `customTourController.acceptBid` |
| Cancel a custom request | request → `cancelled`, pending bids → `rejected` | `customTourController.cancelRequest` |
| Review a completed booking | lock booking → check duplicate → `INSERT` review → update guide rating | `reviewController.createReview` |

**Accepting a bid** changes four things at once. If the booking insert failed after the bid was marked accepted, the data would be inconsistent, so everything runs in one transaction:

```js
// server/controllers/customTourController.js (shortened)
await transaction.begin();

UPDATE CustomTourRequests SET Status = 'fulfilled'
 WHERE RequestID = @requestId AND Status = 'open';          // must affect exactly 1 row

UPDATE TourBids SET Status = 'accepted'
 WHERE BidID = @bidId AND Status = 'pending';                // must affect exactly 1 row

UPDATE TourBids SET Status = 'rejected'
 WHERE RequestID = @requestId AND BidID != @bidId AND Status = 'pending';

INSERT INTO Bookings (..., Status, ...) VALUES (..., 'confirmed', ...);

await transaction.commit();
// any error → await transaction.rollback();
```

The same logic in plain T-SQL, written for a live demo in SSMS (`db/transaction_demo.sql`):

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE dbo.CustomTourRequests SET Status = 'fulfilled'
    WHERE RequestID = (SELECT RequestID FROM dbo.TourBids WHERE BidID = @bidId)
      AND TouristID = @touristId AND Status = 'open';
    IF (@@ROWCOUNT <> 1) THROW 50001, 'Request no longer open.', 1;

    UPDATE dbo.TourBids SET Status = 'accepted'
    WHERE BidID = @bidId AND Status = 'pending';
    IF (@@ROWCOUNT <> 1) THROW 50002, 'Bid already processed.', 1;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    PRINT CONCAT('ROLLBACK: ', ERROR_MESSAGE());
END CATCH;
```

```mermaid
flowchart LR
    B([BEGIN TRANSACTION]) --> S1[Request → fulfilled]
    S1 --> S2[Bid → accepted]
    S2 --> S3[Other bids → rejected]
    S3 --> S4[INSERT confirmed booking]
    S4 --> C([COMMIT])
    S1 -. "0 rows / error" .-> R([ROLLBACK])
    S2 -. "0 rows / error" .-> R
    S3 -. error .-> R
    S4 -. error .-> R
```

**ACID in this project**

| Property | How it shows up |
| --- | --- |
| **Atomicity** | `COMMIT` only after every step succeeds; any thrown error runs `ROLLBACK`. |
| **Consistency** | `CHECK`, `FOREIGN KEY` and `UNIQUE` constraints are enforced inside the transaction, so a commit cannot leave invalid data. |
| **Isolation** | Booking creation uses `SERIALIZABLE` plus `UPDLOCK, HOLDLOCK` (see 9.2). |
| **Durability** | Handled by SQL Server's transaction log once `COMMIT` returns. |

## 9.2 Isolation levels and locking

**Problem:** two tourists try to book the same guide for the same day at the same moment. Both check availability, both see "free", both insert. That is a classic *lost update / phantom* problem.

**Solution:** booking creation runs at the `SERIALIZABLE` isolation level, and the availability checks read with `UPDLOCK, HOLDLOCK`. `UPDLOCK` takes an update lock that two transactions cannot both hold; `HOLDLOCK` keeps a **range lock** until the transaction ends, so no other transaction can insert a booking into the checked date range.

```js
// server/controllers/bookingController.js
await transaction.begin(sql.ISOLATION_LEVEL.SERIALIZABLE);

SELECT BlockedDate FROM GuideAvailability WITH (UPDLOCK, HOLDLOCK)
 WHERE GuideId = @guideId AND BlockedDate >= @startDate AND BlockedDate <= @endDate;

SELECT Id FROM Bookings WITH (UPDLOCK, HOLDLOCK)
 WHERE GuideId = @guideId AND Status IN ('pending', 'confirmed')
   AND NOT (EndDate < @startDate OR StartDate > @endDate);   -- date-range overlap test

INSERT INTO Bookings (...) VALUES (...);
await transaction.commit();
```

```mermaid
sequenceDiagram
    autonumber
    participant A as Tourist A
    participant DB as SQL Server
    participant B as Tourist B
    A->>DB: BEGIN TRAN (SERIALIZABLE)
    A->>DB: SELECT … Bookings WITH (UPDLOCK, HOLDLOCK)
    Note over DB: range lock on guide's dates
    B->>DB: BEGIN TRAN (SERIALIZABLE)
    B->>DB: SELECT … WITH (UPDLOCK, HOLDLOCK)
    Note over B,DB: B waits for A's lock
    A->>DB: INSERT booking
    A->>DB: COMMIT
    Note over DB: lock released
    DB-->>B: overlap found (A's booking)
    B->>DB: ROLLBACK → 409 "already booked"
```

The same locking hints are used when accepting a bid (`TourBids` and `CustomTourRequests` are locked together) and when reviewing a booking, and in the stored procedures `sp_CreateBooking`, `sp_AcceptBid` and `sp_SubmitReview`.

## 9.3 Optimistic concurrency with conditional updates

For single-row status changes the code does not hold long locks. It puts the expected current value in the `WHERE` clause and checks how many rows changed. If another request got there first, zero rows change and the API returns `409`.

```sql
-- bid acceptance
UPDATE TourBids SET Status = 'accepted'
WHERE BidID = @bidId AND Status = 'pending';
-- rowsAffected must be 1, otherwise "This bid has already been processed"
```

Payment updates work the same way (`unpaid → paid`, `paid → refunded`): if the status changed between reading and writing, the API answers "Payment status changed; refresh and try again".

## 9.4 Stored procedures

Four procedures in `db/procedures.sql` package the main multi-step rules as reusable, parameterized programs inside the database. Each wraps its work in `BEGIN TRY … BEGIN TRANSACTION … COMMIT` with `ROLLBACK` in `BEGIN CATCH`, and uses `THROW` for business-rule errors.

| Procedure | Parameters | Does |
| --- | --- | --- |
| `sp_SubmitReview` | `@bookingId`, `@touristId`, `@rating`, `@comment` | Locks the booking, checks it is the tourist's own completed booking, blocks duplicates, inserts the review, recalculates the guide rating |
| `sp_AcceptBid` | `@bidId`, `@touristId` | Request fulfilled, bid accepted, other bids rejected, confirmed booking inserted |
| `sp_CreateBooking` | `@touristId`, `@guideId`, `@tourId`, `@groupSize`, `@startDate`, `@endDate`, `@totalAmount`, `@notes` | Blocked-date and overlap checks with range locks, then insert |
| `sp_CancelTourRequest` | `@requestId`, `@touristId` | Request cancelled, pending bids rejected |

```sql
-- db/procedures.sql (excerpt from sp_SubmitReview)
IF (@rating < 1 OR @rating > 5)
    THROW 50001, 'Rating must be between 1 and 5.', 1;

BEGIN TRY
    BEGIN TRANSACTION;

    SELECT @guideId = GuideId
    FROM dbo.Bookings WITH (UPDLOCK, HOLDLOCK)
    WHERE Id = @bookingId AND TouristUserId = @touristId AND Status = 'completed';

    IF (@guideId IS NULL)
        THROW 50002, 'Only your own completed bookings can be reviewed.', 1;

    IF EXISTS (SELECT 1 FROM dbo.Reviews WHERE BookingId = @bookingId)
        THROW 50003, 'You have already reviewed this booking.', 1;

    INSERT INTO dbo.Reviews (BookingId, TouristUserId, GuideId, Rating, Comment)
    VALUES (@bookingId, @touristId, @guideId, @rating, @comment);
    ...
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH
```

`db/procedure_demo.sql` walks through a full story with `EXEC`: a tourist books a tour with `sp_CreateBooking`, the booking appears as `pending` in `vw_BookingDetails`, and the guide confirms it.

> The API runs the same rules as Node.js transactions (9.1), so the procedures are the database-side version of that logic and can be run directly in SSMS.

## 9.5 Triggers

Four triggers in `db/triggers.sql` keep derived data and notifications correct even if application code forgets a step. They use the `inserted` and `deleted` pseudo-tables.

| Trigger | Table / event | Effect |
| --- | --- | --- |
| `trg_Reviews_AfterInsert` | `Reviews` AFTER INSERT | Recalculates `Guides.Rating` (AVG) and `TotalReviews` (COUNT) |
| `trg_Messages_AfterInsert` | `Messages` AFTER INSERT | Copies the newest message into `Conversations.LastMessage` / `LastMessageAt` |
| `trg_Bookings_AfterUpdate_Notify` | `Bookings` AFTER UPDATE | Inserts a tourist notification when status becomes confirmed, cancelled or completed |
| `trg_Bookings_AfterInsert_NotifyGuide` | `Bookings` AFTER INSERT | Inserts a guide notification for a new booking |

```sql
-- db/triggers.sql: compare old (deleted) and new (inserted) rows
CREATE OR ALTER TRIGGER dbo.trg_Bookings_AfterUpdate_Notify
ON dbo.Bookings
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO dbo.TouristNotifications (TouristUserId, Type, Title, Body, LinkUrl)
    SELECT i.TouristUserId, 'booking',
           CASE LOWER(i.Status)
               WHEN 'confirmed' THEN 'Booking confirmed'
               WHEN 'cancelled' THEN 'Booking cancelled'
               WHEN 'completed' THEN 'Tour completed'
               ELSE 'Booking updated'
           END,
           CONCAT('Your booking #', i.Id, ' is now ', i.Status, '.'),
           '/dashboard'
    FROM inserted i
    INNER JOIN deleted d ON d.Id = i.Id
    WHERE i.Status <> d.Status
      AND LOWER(i.Status) IN ('confirmed', 'cancelled', 'completed');
END;
```

```mermaid
flowchart LR
    U["UPDATE Bookings<br/>SET Status = 'confirmed'"] --> T{{trg_Bookings_AfterUpdate_Notify}}
    T -- "inserted vs deleted:<br/>status changed?" --> N[(TouristNotifications)]
    R["INSERT INTO Reviews"] --> T2{{trg_Reviews_AfterInsert}}
    T2 -- "AVG / COUNT" --> G[(Guides.Rating,<br/>TotalReviews)]
    M["INSERT INTO Messages"] --> T3{{trg_Messages_AfterInsert}}
    T3 --> C[(Conversations.LastMessage)]
```

**Side effect handled in code:** SQL Server does not allow a plain `OUTPUT INSERTED.*` on a table that has triggers. Inserts into `Bookings` and `Reviews` therefore use `OUTPUT … INTO @table` and then `SELECT` from that table variable:

```sql
DECLARE @newBooking TABLE (Id INT, TouristUserId INT, GuideId INT, ...);
INSERT INTO Bookings (...)
OUTPUT INSERTED.Id, INSERTED.TouristUserId, INSERTED.GuideId, ... INTO @newBooking
VALUES (...);
SELECT * FROM @newBooking;
```

## 9.6 Views

Five views in `db/views.sql` save complex joins and aggregates under a name.

| View | Built from | Used by |
| --- | --- | --- |
| `vw_BookingDetails` | `Bookings` ⨝ `Users` (tourist) ⨝ `Users` (guide) ⟕ `GuideTours`, plus a computed 48-hour `CancellationDeadline` and `CanCancel` flag | `GET /api/bookings` |
| `vw_GuideEarnings` | `Guides` ⟕ `Bookings`, `GROUP BY` guide, `SUM` with `CASE` | `GET /api/analytics/guide-booking-summary` |
| `vw_MonthlyRevenue` | `Bookings` grouped by `FORMAT(CreatedAt, 'yyyy-MM')` with `COUNT`, `SUM`, `MIN`, `MAX`, `AVG` | `GET /api/analytics/monthly-revenue` |
| `vw_GuideDirectory` | `Guides` ⟕ `Users`, `COALESCE(DailyRate, RatePerDay)` | ad-hoc queries and demos |
| `vw_OpenCustomRequests` | `CustomTourRequests` ⨝ `Users` with correlated bid-count subqueries | ad-hoc queries and demos |

```sql
-- db/views.sql: computed columns inside a view
DATEADD(HOUR, -48, CAST(b.StartDate AS DATETIME2)) AS CancellationDeadline,
CASE WHEN SYSUTCDATETIME() < DATEADD(HOUR, -48, CAST(b.StartDate AS DATETIME2))
     THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT) END AS CanCancel,
...
FROM dbo.Bookings b
INNER JOIN dbo.Users tourist ON tourist.Id = b.TouristUserId
INNER JOIN dbo.Users guide   ON guide.Id   = b.GuideId     -- self-join on Users
LEFT JOIN dbo.GuideTours gt  ON gt.Id = b.TourId;          -- direct bookings have no tour
```

## 9.7 Joins

| Join type | Example | Why this join |
| --- | --- | --- |
| `INNER JOIN` | bookings with tourist and guide names | both sides must exist |
| `LEFT JOIN` | bookings ⟕ `GuideTours` | direct (non-package) bookings have no tour |
| Self-join | `Users tourist` and `Users guide` in `vw_BookingDetails` | both roles live in one `Users` table |
| `FULL JOIN` | `/analytics/user-guide-match` | shows users with no bookings **and** guides with no bookings |
| `CROSS JOIN` + `CROSS APPLY STRING_SPLIT` | `/analytics/city-specialty-matrix` | every city × specialty combination from a comma-separated column |

```sql
-- server/controllers/analyticsController.js
FROM Users u
FULL JOIN Bookings b ON u.Id = b.TouristUserId
FULL JOIN Guides g   ON g.Id = b.GuideId

FROM Guides g
CROSS JOIN (
  SELECT DISTINCT value AS Specialty
  FROM Guides
  CROSS APPLY STRING_SPLIT(Specialties, ',')
) s
```

## 9.8 Aggregation, GROUP BY and HAVING

`HAVING` filters **groups after aggregation**, unlike `WHERE`, which filters rows before. The landing page's top cities come from:

```sql
-- server/controllers/guideController.js: GET /api/guides/top-rated
SELECT g.City,
       COUNT(*) AS guideCount,
       AVG(COALESCE(g.DailyRate, g.RatePerDay)) AS avgDailyRate,
       MIN(COALESCE(g.DailyRate, g.RatePerDay)) AS minDailyRate,
       MAX(COALESCE(g.DailyRate, g.RatePerDay)) AS maxDailyRate,
       AVG(g.Rating) AS avgRating
FROM Guides g
WHERE g.IsActive = 1            -- row filter
GROUP BY g.City
HAVING COUNT(*) >= @minReviews  -- group filter (query parameter)
ORDER BY avgRating DESC
```

Other aggregates: conditional sums in `vw_GuideEarnings` (`SUM(CASE WHEN b.Status = 'completed' THEN b.TotalAmount ELSE 0 END)`), monthly `COUNT/SUM/MIN/MAX/AVG` in `vw_MonthlyRevenue`, `AVG`/`COUNT` in the review trigger, and unread message counts in the chat list.

## 9.9 Subqueries and EXISTS

```sql
-- correlated subquery in vw_OpenCustomRequests
(SELECT COUNT(*) FROM dbo.TourBids tb
  WHERE tb.RequestID = ctr.RequestID AND tb.Status = 'pending') AS BidCount

-- NOT EXISTS in tour browsing: hide guides who are busy on the chosen date
(@availableDate IS NULL OR NOT EXISTS (
   SELECT 1 FROM GuideAvailability ga
   WHERE ga.GuideId = gt.GuideId AND ga.BlockedDate = @availableDate))
```

## 9.10 Pagination with OFFSET / FETCH

List endpoints page on the server instead of returning every row:

```sql
ORDER BY ...
OFFSET @offset ROWS FETCH NEXT @pageSize ROWS ONLY
```

Used by guide explore, tour browsing, the guide directory, custom requests and reviews. Chat history uses **keyset pagination** instead (`before` = last message ID), which stays fast as a conversation grows.

## 9.11 Integrity constraints

| Constraint | Examples in `db/schema.sql` |
| --- | --- |
| `PRIMARY KEY` + `IDENTITY` | every table has a surrogate `Id` / `…ID` key |
| `FOREIGN KEY` | bookings → users and tours, bids → requests, messages → conversations, … |
| `ON DELETE CASCADE` | favourites and notifications are removed with their user |
| `UNIQUE` | `Users.Email`; one favourite per (tourist, guide) pair; one review per booking |
| `CHECK` (domain) | `Role IN ('tourist','guide','admin')`, every status enum, `Rating BETWEEN 1 AND 5` |
| `CHECK` (row) | `EndDate >= StartDate` on bookings, requests and offers; `Price >= 0`, `DurationHours > 0`, `MaxGroupSize > 0` |
| `DEFAULT` | `Status = 'pending'`, `PaymentStatus = 'unpaid'`, `CreatedAt = SYSUTCDATETIME()` |

```sql
Status        NVARCHAR(20) NOT NULL DEFAULT 'pending'
              CHECK (Status IN ('pending','confirmed','completed','cancelled')),
PaymentStatus NVARCHAR(20) NOT NULL DEFAULT 'unpaid'
              CHECK (PaymentStatus IN ('unpaid','paid','refunded')),
CONSTRAINT CHK_Bookings_Dates CHECK (EndDate >= StartDate)
```

SQL Server allows only one cascade path between two tables, so `TouristFavoriteGuides` cascades on the tourist side only (two cascading keys to `Users` are rejected with error 1785).

## 9.12 Indexes

`db/schema.sql` defines about 40 non-clustered indexes on the most common filters: bookings by tourist, guide and status; tours by guide; messages by conversation; blocked dates by guide. Notifications use **composite** indexes that match their query order:

```sql
CREATE INDEX IX_TouristNotifications_UserDate ON TouristNotifications(TouristUserId, CreatedAt DESC);
```

**Filtered unique indexes** enforce rules that a normal `UNIQUE` constraint cannot:

```sql
-- one review per booking, while open reviews (BookingId NULL) are unlimited
CREATE UNIQUE INDEX UQ_Reviews_Booking ON Reviews(BookingId) WHERE BookingId IS NOT NULL;

-- at most one pending verification request per guide
CREATE UNIQUE INDEX UX_GuideVerificationRequests_Pending
    ON GuideVerificationRequests(GuideUserId) WHERE Status = 'pending';

-- a Google account can link to only one user
CREATE UNIQUE INDEX UX_Users_ProviderId ON Users(Provider, ProviderId) WHERE ProviderId IS NOT NULL;
```

See the full index table in [3.5](03-database-design.md#35-indexes-and-constraints).

## 9.13 Normalization

The schema is in **third normal form** apart from a few deliberate, documented exceptions (for example the cached `Guides.Rating` and `Conversations.LastMessage`, which triggers keep correct). See [3.4](03-database-design.md#34-normalization).

## 9.14 Parameterized queries

Every value reaches SQL Server as a typed parameter, never by string concatenation, which prevents SQL injection:

```js
// server/config/db.js
export async function query(sqlString, params = {}) {
  const pool = await getPool();
  const request = pool.request();
  for (const [key, value] of Object.entries(params)) {
    request.input(key, value);          // bound parameter, not string concatenation
  }
  const result = await request.query(sqlString);
  return result.recordset;
}
```

## 9.15 Idempotent migrations

Migration scripts can be run any number of times. They check the system catalog before changing anything, and views, procedures and triggers use `CREATE OR ALTER`:

```sql
IF COL_LENGTH('Users', 'ProviderId') IS NULL
    ALTER TABLE Users ADD ProviderId NVARCHAR(255) NULL;

IF NOT EXISTS (SELECT 1 FROM sys.columns
               WHERE object_id = OBJECT_ID('dbo.Reviews') AND name = 'GuideId')
    ALTER TABLE dbo.Reviews ADD GuideId INT NULL;
```

CI applies `schema.sql`, both migrations and the seed to a fresh SQL Server 2022 container on every push, then checks that all 5 views, 4 procedures and 4 triggers exist.

## How to demo in SSMS

1. Create the database and run `db/schema.sql`, then `npm --prefix server run migrate:ui`, `migrate:db-objects` and `seed`.
2. Open `db/transaction_demo.sql`, set the IDs at the top to real rows, and run each block to show `COMMIT` and `ROLLBACK`.
3. Open `db/procedure_demo.sql` and run it step by step to show `EXEC` of a procedure, the view and the trigger-created notification.
4. To show locking, open two query windows, run `BEGIN TRAN` plus the `SELECT … WITH (UPDLOCK, HOLDLOCK)` from 9.2 in the first, then the same `SELECT` in the second: it waits until the first window runs `COMMIT` or `ROLLBACK`.
