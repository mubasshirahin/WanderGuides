# 5. Data Flow Diagrams

> Part of the [WanderGuides design documentation](README.md)

Notation: rectangles are external entities, rounded boxes are processes and cylinders are data stores.

## 5.1 Level 0: context diagram

```mermaid
flowchart LR
    T[Tourist]
    G[Guide]
    A[Admin]
    GO[Google OAuth]

    S((0<br/>WanderGuides<br/>system))

    T -- "credentials, searches, bookings,<br/>custom requests, messages, reviews" --> S
    S -- "guides, tours, booking status,<br/>bids, messages, notifications" --> T
    G -- "profile, tours, blocked dates,<br/>booking decisions, bids, replies" --> S
    S -- "bookings, requests, earnings,<br/>messages, notifications" --> G
    A -- "verification decisions,<br/>directory edits, refunds" --> S
    S -- "verification queue, analytics" --> A
    S -- "access token" --> GO
    GO -- "email, name, picture, sub" --> S
```

## 5.2 Level 1: main processes

```mermaid
flowchart TB
    T[Tourist]
    G[Guide]
    A[Admin]
    GO[Google OAuth]

    P1(1.0<br/>Authenticate)
    P2(2.0<br/>Manage listings<br/>and tours)
    P3(3.0<br/>Search and<br/>browse)
    P4(4.0<br/>Handle<br/>bookings)
    P5(5.0<br/>Custom tours<br/>and bids)
    P6(6.0<br/>Chat and<br/>notify)
    P7(7.0<br/>Reviews and<br/>verification)
    P8(8.0<br/>Analytics)

    D1[(D1 Users)]
    D2[(D2 Guides and GuideTours)]
    D3[(D3 Bookings and GuideAvailability)]
    D4[(D4 CustomTourRequests and TourBids)]
    D5[(D5 Conversations and Messages)]
    D6[(D6 Notifications)]
    D7[(D7 Reviews and VerificationRequests)]

    T -- credentials --> P1
    G -- credentials --> P1
    A -- credentials --> P1
    P1 <--> GO
    P1 <--> D1
    P1 -- JWT --> T

    G -- "profile, tours" --> P2
    P2 --> D2
    A -- "directory edits" --> P2

    T -- "filters, date" --> P3
    D2 --> P3
    D3 -- "blocked and booked dates" --> P3
    P3 -- "guides, tours, availability" --> T

    T -- "booking request, cancel" --> P4
    G -- "confirm, complete, paid, blocked dates" --> P4
    A -- refund --> P4
    P4 <--> D3
    D2 -- "price, group size" --> P4
    P4 --> D6

    T -- "request, accept or decline" --> P5
    G -- bid --> P5
    P5 <--> D4
    P5 -- "confirmed booking" --> D3
    P5 --> D6

    T -- message --> P6
    G -- message --> P6
    P6 <--> D5
    P6 --> D6
    D6 -- notifications --> T
    D6 -- notifications --> G

    T -- review --> P7
    G -- "reply, verification request" --> P7
    A -- "approve or reject" --> P7
    D3 -- "completed bookings" --> P7
    P7 <--> D7
    P7 -- "rating, verified flag" --> D2

    D2 --> P8
    D3 --> P8
    P8 -- reports --> A
```

## 5.3 Level 2: booking process (4.0)

```mermaid
flowchart TB
    T[Tourist]
    G[Guide]

    P41(4.1<br/>Validate request)
    P42(4.2<br/>Resolve guide<br/>and price)
    P43(4.3<br/>Check<br/>availability)
    P44(4.4<br/>Store booking)
    P45(4.5<br/>Notify)
    P46(4.6<br/>Change status)
    P47(4.7<br/>Record payment)

    D2[(D2 Guides and GuideTours)]
    D3a[(D3a GuideAvailability)]
    D3b[(D3b Bookings)]
    D6[(D6 Notifications)]

    T -- "guideId or tourId, dates, group size" --> P41
    P41 -- "400 field errors" --> T
    P41 -- "valid request" --> P42
    D2 -- "daily rate, package price, max group size" --> P42
    P42 -- "guide user ID, total amount" --> P43
    D3a -- "blocked dates" --> P43
    D3b -- "pending and confirmed bookings" --> P43
    P43 -- "409 conflict" --> T
    P43 -- "dates free" --> P44
    P44 --> D3b
    P44 --> P45
    P45 --> D6
    D6 -- "new booking" --> G

    G -- "confirm, decline, complete" --> P46
    T -- "cancel" --> P46
    P46 <--> D3b
    P46 --> D6
    D6 -- "status change" --> T

    G -- "mark paid" --> P47
    P47 <--> D3b
```

Steps 4.3 and 4.4 run inside one `SERIALIZABLE` transaction, so two tourists booking the same guide for the same day at the same moment cannot both succeed.
