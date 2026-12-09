# 4. UML Diagrams

> Part of the [WanderGuides design documentation](README.md)

## 4.1 Class diagram: domain model

The backend has no ORM, so these classes describe the domain as stored in SQL Server and handled by the controllers.

```mermaid
classDiagram
    class User {
        +int id
        +string fullName
        +string email
        +string passwordHash
        +Role role
        +string provider
        +string providerId
        +bool isActive
    }
    class GuideListing {
        +int id
        +int userId
        +string city
        +string specialties
        +string languages
        +decimal hourlyRate
        +decimal dailyRate
        +decimal rating
        +int totalReviews
        +bool isVerified
    }
    class TouristProfile {
        +int userId
        +string country
        +string travelInterests
        +string emergencyContactName
    }
    class TourPackage {
        +int id
        +int guideId
        +string title
        +string location
        +decimal price
        +int durationHours
        +int maxGroupSize
        +string itinerary
        +int viewCount
        +bool isActive
    }
    class Booking {
        +int id
        +int touristUserId
        +int guideId
        +int tourId
        +int groupSize
        +date startDate
        +date endDate
        +BookingStatus status
        +PaymentStatus paymentStatus
        +decimal totalAmount
        +canCancel() bool
    }
    class Review {
        +int id
        +int bookingId
        +int rating
        +string comment
        +string guideResponse
    }
    class CustomTourRequest {
        +int requestId
        +int touristId
        +string destination
        +date startDate
        +date endDate
        +int groupSize
        +decimal budget
        +RequestStatus status
    }
    class TourBid {
        +int bidId
        +int requestId
        +int guideId
        +decimal offeredPrice
        +BidStatus status
    }
    class Conversation {
        +int conversationId
        +int touristId
        +int guideId
        +string lastMessage
    }
    class Message {
        +int messageId
        +int senderId
        +int receiverId
        +string messageText
        +bool isRead
    }
    class BlockedDate {
        +int guideId
        +date blockedDate
        +string reason
    }
    class VerificationRequest {
        +int id
        +int guideUserId
        +string requestNote
        +VerificationStatus status
        +string adminNote
    }
    class Role {
        <<enumeration>>
        tourist
        guide
        admin
    }
    class BookingStatus {
        <<enumeration>>
        pending
        confirmed
        completed
        cancelled
    }
    class PaymentStatus {
        <<enumeration>>
        unpaid
        paid
        refunded
    }

    User "1" -- "0..1" GuideListing : has
    User "1" -- "0..1" TouristProfile : has
    User "1" -- "*" TourPackage : publishes
    User "1" -- "*" Booking : books
    TourPackage "0..1" -- "*" Booking : booked as
    Booking "1" -- "0..1" Review : reviewed in
    User "1" -- "*" CustomTourRequest : posts
    CustomTourRequest "1" *-- "*" TourBid : receives
    User "1" -- "*" TourBid : places
    Conversation "1" *-- "*" Message : contains
    User "1" -- "*" BlockedDate : blocks
    User "1" -- "*" VerificationRequest : submits
    User ..> Role
    Booking ..> BookingStatus
    Booking ..> PaymentStatus
```

## 4.2 Class diagram: API layer

Each request passes through middleware functions before it reaches a controller. Controllers share one connection pool through `db.js`.

```mermaid
classDiagram
    class ExpressApp {
        +cors(CLIENT_ORIGIN)
        +securityHeaders()
        +json(limit 1mb)
        +errorHandler()
    }
    class AuthMiddleware {
        +auth(req, res, next)
    }
    class RoleMiddleware {
        +requireRole(roles)
    }
    class ValidateMiddleware {
        +validate(schema)
        +validateQuery(schema)
    }
    class ZodSchemas {
        +registerSchema
        +loginSchema
        +bookingSchema
        +customTourRequestSchema
        +tourBidSchema
        +exploreQuerySchema
    }
    class AuthController {
        +register()
        +login()
        +googleAuth()
        +me()
    }
    class BookingController {
        +getAllBookings()
        +createBooking()
        +updateBookingStatus()
        +updatePaymentStatus()
    }
    class CustomTourController {
        +createRequest()
        +getOpenRequests()
        +createBid()
        +acceptBid()
        +declineBid()
        +cancelRequest()
    }
    class GuideController {
        +exploreGuides()
        +browseTours()
        +checkTourAvailability()
        +getTopRatedGuides()
        +updateGuideProfile()
    }
    class ReviewController {
        +createReview()
        +createGuideReview()
        +respondToReview()
    }
    class SocketServer {
        +initSocket(server)
        +getIO()
        +onSendMessage()
    }
    class Db {
        +query(sql, params)
        +getPool()
    }
    class AppError {
        +string message
        +int statusCode
        +array errors
    }

    ExpressApp --> AuthMiddleware
    ExpressApp --> RoleMiddleware
    ExpressApp --> ValidateMiddleware
    ValidateMiddleware --> ZodSchemas
    ExpressApp --> AuthController
    ExpressApp --> BookingController
    ExpressApp --> CustomTourController
    ExpressApp --> GuideController
    ExpressApp --> ReviewController
    AuthController --> Db
    BookingController --> Db
    CustomTourController --> Db
    GuideController --> Db
    ReviewController --> Db
    SocketServer --> Db
    BookingController --> SocketServer
    CustomTourController --> SocketServer
    BookingController ..> AppError
    AuthMiddleware ..> AppError
```

## 4.3 Sequence diagram: login and role check

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as React SPA
    participant API as Express API
    participant DB as SQL Server
    U->>UI: Enter email, password, choose Tourist or Guide
    UI->>API: POST /api/auth/login
    API->>API: Zod loginSchema
    alt email = ADMIN_EMAIL
        API->>API: compare with ADMIN_PASSWORD
        API->>DB: find or create admin row
        API-->>UI: 200 token (role admin)
    else regular user
        API->>DB: SELECT user by email
        alt not found
            API-->>UI: 401 Invalid credentials
        else role differs from chosen role
            API-->>UI: 403 "registered as X, sign in as X"
        else role matches
            API->>API: bcrypt.compare
            API-->>UI: 200 JWT (7 days) + user
        end
    end
    UI->>UI: store token in sessionStorage
```

## 4.4 Sequence diagram: book a tour package

```mermaid
sequenceDiagram
    autonumber
    actor T as Tourist
    participant UI as React SPA
    participant API as Express API
    participant DB as SQL Server
    actor G as Guide
    T->>UI: Choose package, date and group size
    UI->>API: GET /api/guides/tours/{id}/availability?date=
    API-->>UI: available true or false
    UI->>API: POST /api/bookings (Bearer JWT)
    API->>API: auth, requireRole(tourist), Zod bookingSchema
    API->>DB: load active package and guide
    API->>API: single date? group size within MaxGroupSize?
    API->>DB: BEGIN TRAN SERIALIZABLE
    API->>DB: SELECT blocked dates WITH (UPDLOCK, HOLDLOCK)
    API->>DB: SELECT overlapping pending/confirmed bookings
    alt conflict
        API->>DB: ROLLBACK
        API-->>UI: 409 Conflict
    else free
        API->>DB: INSERT booking (pending, total = package price)
        API->>DB: COMMIT
        DB-->>DB: trg_Bookings_AfterInsert_NotifyGuide
        API->>DB: INSERT guide notification
        API-->>G: socket guide_notification:new
        API-->>UI: 201 booking
    end
```

## 4.5 Sequence diagram: custom tour and bid acceptance

```mermaid
sequenceDiagram
    autonumber
    actor T as Tourist
    participant API as Express API
    participant DB as SQL Server
    actor G1 as Guide A
    actor G2 as Guide B
    T->>API: POST /api/custom-tours (destination, dates, budget)
    API->>DB: INSERT request (open)
    API-->>G1: notification "new custom tour request"
    API-->>G2: notification "new custom tour request"
    G1->>API: POST /api/custom-tours/{id}/bids
    API->>DB: INSERT bid (pending)
    G2->>API: POST /api/custom-tours/{id}/bids
    API->>DB: INSERT bid (pending)
    T->>API: PUT /api/custom-tours/bids/{bidA}/accept
    API->>DB: BEGIN TRAN, lock bid and request
    API->>DB: UPDATE request SET fulfilled WHERE open
    API->>DB: UPDATE bid A SET accepted WHERE pending
    API->>DB: UPDATE other bids SET rejected
    API->>DB: INSERT booking (confirmed, total = offered price)
    API->>DB: COMMIT
    API-->>G1: socket custom_tour:bid_accepted
    API-->>G2: socket custom_tour:bid_rejected
    API-->>T: 200 booking
```

## 4.6 Sequence diagram: real-time chat message

```mermaid
sequenceDiagram
    autonumber
    actor T as Tourist
    participant S as Socket.IO server
    participant DB as SQL Server
    actor G as Guide
    T->>S: connect with auth.token (JWT)
    S->>S: jwt.verify, join room userId
    T->>S: send_message { conversationId, messageText }
    S->>DB: load conversation, check membership
    alt not a member
        S-->>T: ack { ok: false, Forbidden }
    else member
        S->>DB: INSERT message
        DB-->>DB: trg_Messages_AfterInsert updates LastMessage
        S->>DB: INSERT guide notification
        S-->>G: receive_message
        S-->>G: guide_notification:new
        S-->>T: ack { ok: true, message }
    end
```

## 4.7 Sequence diagram: review and rating update

```mermaid
sequenceDiagram
    autonumber
    actor T as Tourist
    participant API as Express API
    participant DB as SQL Server
    T->>API: POST /api/reviews { bookingId, rating, comment }
    API->>API: role tourist, rating integer 1-5
    API->>DB: BEGIN TRAN
    API->>DB: SELECT booking
    alt not owner or not completed
        API->>DB: ROLLBACK
        API-->>T: 403
    else already reviewed
        API->>DB: ROLLBACK
        API-->>T: 409
    else ok
        API->>DB: INSERT review
        DB-->>DB: trg_Reviews_AfterInsert recalculates rating
        API->>DB: UPDATE Guides rating and TotalReviews
        API->>DB: COMMIT
        API-->>T: 201 review
    end
```

## 4.8 Activity diagram: tourist plans a trip

```mermaid
flowchart TD
    A([Start]) --> B[Explore guides or browse tours]
    B --> C{Found a good fit?}
    C -- yes --> D[Open package and pick date]
    D --> E{Date available?}
    E -- no --> D
    E -- yes --> F[Book package]
    F --> G[Booking pending]
    C -- no --> H[Post custom tour request]
    H --> I[Wait for bids]
    I --> J{Accept a bid?}
    J -- decline all --> K[Cancel request]
    K --> Z([End])
    J -- accept --> L[Booking confirmed]
    G --> M{Guide confirms?}
    M -- declines --> Z
    M -- confirms --> L
    L --> N{Change of plans more than 48 h before?}
    N -- yes --> O[Cancel booking]
    O --> Z
    N -- no --> P[Take the tour]
    P --> Q[Guide marks completed]
    Q --> R[Leave a review]
    R --> Z
```

## 4.9 Activity diagram: guide handles a booking

```mermaid
flowchart TD
    A([New booking notification]) --> B[Open Bookings]
    B --> C{Available and willing?}
    C -- no --> D[Decline: pending to cancelled]
    D --> Z([End])
    C -- yes --> E[Confirm: pending to confirmed]
    E --> F[Chat with tourist about meeting point]
    F --> G{Tourist cancels 48 h or more before?}
    G -- yes --> Z
    G -- no --> H[Run the tour]
    H --> I[Mark completed]
    I --> J{Payment received?}
    J -- yes --> K[Mark paid]
    J -- not yet --> L[Shows as unpaid earnings]
    K --> M[Reply to the tourist's review]
    L --> M
    M --> Z
```

## 4.10 State machine: booking status

```mermaid
stateDiagram-v2
    [*] --> pending : tourist books
    [*] --> confirmed : tourist accepts a bid
    pending --> confirmed : guide confirms
    pending --> cancelled : guide declines
    pending --> cancelled : tourist cancels (more than 48 h before)
    confirmed --> cancelled : tourist cancels (more than 48 h before)
    confirmed --> completed : guide marks completed
    completed --> [*]
    cancelled --> [*]
```

## 4.11 State machine: payment status

```mermaid
stateDiagram-v2
    [*] --> unpaid
    unpaid --> paid : guide or admin records payment
    paid --> refunded : admin refunds
    refunded --> [*]
```

A guide can only record payment for their own booking once it is `confirmed` or `completed`. A `cancelled` booking cannot change payment status. The update is conditional on the current value, so two parallel requests cannot both apply.

## 4.12 State machine: custom tour request

```mermaid
stateDiagram-v2
    [*] --> open : tourist posts
    open --> fulfilled : tourist accepts a bid
    open --> cancelled : tourist cancels
    fulfilled --> [*]
    cancelled --> [*]
```

## 4.13 State machine: tour bid

```mermaid
stateDiagram-v2
    [*] --> pending : guide bids
    pending --> pending : guide revises offer
    pending --> accepted : tourist accepts
    pending --> rejected : tourist declines
    pending --> rejected : another bid accepted
    pending --> rejected : request cancelled
    accepted --> [*]
    rejected --> [*]
```

## 4.14 State machine: guide verification

```mermaid
stateDiagram-v2
    [*] --> pending : guide submits note
    pending --> approved : admin approves (guide verified)
    pending --> rejected : admin rejects with note
    rejected --> [*] : guide may submit a new request
    approved --> [*]
```
