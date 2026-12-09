# 2. Use Case Model

> Part of the [WanderGuides design documentation](README.md)

## 2.1 Use case diagram

Mermaid has no native UML use case notation, so actors are drawn as rounded nodes and use cases as stadium shapes inside the system boundary.

```mermaid
flowchart LR
    Guest([👤 Guest])
    Tourist([🧳 Tourist])
    Guide([🧭 Guide])
    Admin([🛡️ Admin])
    Google([🔐 Google])

    subgraph WG["WanderGuides system"]
        UC1([Register / log in])
        UC2([Sign in with Google])
        UC3([Explore guides])
        UC4([Browse tour packages])
        UC5([Book guide or package])
        UC6([Cancel booking])
        UC7([Post custom tour request])
        UC8([Accept or decline bid])
        UC9([Save tours and guides])
        UC10([Chat in real time])
        UC11([Review a guide])
        UC12([Manage tour packages])
        UC13([Block calendar dates])
        UC14([Confirm / complete booking])
        UC15([Bid on custom request])
        UC16([Record payment])
        UC17([Reply to review])
        UC18([Request verification])
        UC19([Review verification])
        UC20([Manage guide directory])
        UC21([View analytics])
        UC22([Refund payment])
    end

    Guest --> UC1
    Guest --> UC3
    Guest --> UC4
    UC2 -. uses .-> Google

    Tourist --> UC2
    Tourist --> UC5
    Tourist --> UC6
    Tourist --> UC7
    Tourist --> UC8
    Tourist --> UC9
    Tourist --> UC10
    Tourist --> UC11

    Guide --> UC2
    Guide --> UC10
    Guide --> UC12
    Guide --> UC13
    Guide --> UC14
    Guide --> UC15
    Guide --> UC16
    Guide --> UC17
    Guide --> UC18

    Admin --> UC16
    Admin --> UC19
    Admin --> UC20
    Admin --> UC21
    Admin --> UC22
```

## 2.2 Actor–use case matrix

| Use case | Guest | Tourist | Guide | Admin |
| --- | :---: | :---: | :---: | :---: |
| Register / log in | ✅ | ✅ | ✅ | ✅ (env login) |
| Sign in with Google | | ✅ | ✅ | ❌ |
| Explore guides, browse tours | ✅ | ✅ | ✅ | ✅ |
| Book a guide or package | | ✅ | | |
| Cancel a booking | | ✅ (48 h rule) | ✅ (pending only) | |
| Confirm / complete a booking | | | ✅ | |
| Post custom tour request, accept bid | | ✅ | | |
| Bid on a custom request | | | ✅ | |
| Save tours and guides | | ✅ | | |
| Chat | | ✅ | ✅ | |
| Review a guide | | ✅ | | |
| Reply to a review | | | ✅ | |
| Manage tour packages and calendar | | | ✅ | |
| Mark booking paid | | | ✅ | ✅ |
| Refund a paid booking | | | | ✅ |
| Request verification | | | ✅ | |
| Approve / reject verification | | | | ✅ |
| Manage guide directory | | | own listing | ✅ |
| Analytics | | | | ✅ |

## 2.3 Detailed use case specifications

### UC5: Book a guide or tour package

| Field | Description |
| --- | --- |
| **Actor** | Tourist |
| **Preconditions** | The tourist is signed in. The guide and package are active. |
| **Main flow** | 1. The tourist opens a package and picks a date and group size. 2. The client may call `GET /guides/tours/{id}/availability`. 3. The client sends `POST /api/bookings`. 4. The API validates the body with Zod. 5. It loads the package and checks the group size and that the dates are a single day. 6. It opens a `SERIALIZABLE` transaction and locks the guide's blocked dates and overlapping bookings. 7. It inserts the booking as `pending` with the computed total and commits. 8. The guide is notified. |
| **Alternative flows** | 5a. Package inactive → 404. 5b. Group size out of range → 400. 6a. Date blocked or already booked → 409, rollback. |
| **Postconditions** | A `pending` booking exists and the guide has a notification. |
| **Rules** | BR-03, BR-04, BR-05, BR-06 |

### UC8: Accept a bid

| Field | Description |
| --- | --- |
| **Actor** | Tourist |
| **Preconditions** | The tourist owns an `open` custom tour request with at least one `pending` bid. |
| **Main flow** | 1. The tourist compares bids and chooses one. 2. The client sends `PUT /api/custom-tours/bids/{bidId}/accept`. 3. In one transaction the API locks the bid and request, sets the request to `fulfilled`, the bid to `accepted`, every other pending bid to `rejected`, and inserts a `confirmed` booking at the offered price. 4. It commits and notifies the winning and losing guides. |
| **Alternative flows** | 3a. Not the request owner → 403. 3b. Request no longer open or bid already processed → 400/409, rollback. |
| **Postconditions** | The request is closed and a confirmed booking exists for the chosen guide. |
| **Rules** | BR-11, BR-12 |

### UC14: Confirm or complete a booking

| Field | Description |
| --- | --- |
| **Actor** | Guide |
| **Preconditions** | The booking belongs to the guide. |
| **Main flow** | 1. The guide opens Bookings. 2. They confirm a pending booking (`PATCH /bookings/{id}` with `confirmed`). 3. After the tour they mark it `completed`. 4. The tourist receives a notification for each change. |
| **Alternative flows** | 2a. Decline instead: `cancelled` from `pending`. 2b. Any other transition → 400. 2c. Booking of another guide → 403. |
| **Postconditions** | The booking status changes; a completed booking can now be reviewed and marked paid. |
| **Rules** | BR-07, BR-09 |

### UC11: Review a guide

| Field | Description |
| --- | --- |
| **Actor** | Tourist |
| **Preconditions** | For a booking review, the tourist owns a `completed` booking with no review yet. |
| **Main flow** | 1. The tourist opens Reviews, which lists pending reviews. 2. They submit a rating of 1–5 and a comment (`POST /api/reviews`). 3. In one transaction the API checks the booking, inserts the review and recalculates the guide's average rating and review count. |
| **Alternative flows** | 1a. Open review from the explore page (`POST /api/reviews/guide`), with no booking needed. 3a. Booking not completed → 403. 3b. Already reviewed → 409. |
| **Postconditions** | The review is public and the guide's rating is updated. |
| **Rules** | BR-13, BR-14 |

### UC19: Review a verification request

| Field | Description |
| --- | --- |
| **Actor** | Admin |
| **Preconditions** | A guide has a `pending` verification request. |
| **Main flow** | 1. The admin opens Guide Verifications, which lists pending requests first. 2. They approve or reject (`PUT /api/guide-verifications/{id}/review`). 3. The request is stamped with the admin, time and note, and the guide's `IsVerified` flag is set. |
| **Alternative flows** | 2a. Reject without a note → 400. 2b. Request already reviewed → 404. |
| **Postconditions** | The guide shows a verified badge, or can submit a new request after a rejection. |
| **Rules** | BR-15 |

## 2.4 User stories

| ID | As a… | I want to… | So that… |
| --- | --- | --- | --- |
| US-01 | tourist | filter guides by city, price and rating | I can shortlist guides I can afford |
| US-02 | tourist | see a package's itinerary and meeting point | I know what the day looks like before I book |
| US-03 | tourist | be told immediately if a date is taken | I don't wait for a guide to decline |
| US-04 | tourist | post my own trip with a budget | guides compete to offer me the best plan |
| US-05 | tourist | cancel up to 48 hours before | I have flexibility while the guide keeps a fair notice period |
| US-06 | tourist | chat with a guide before booking | I can ask questions first |
| US-07 | guide | block days I'm unavailable | nobody books me when I can't work |
| US-08 | guide | see earnings split into paid, unpaid and expected | I know what I'm owed |
| US-09 | guide | reply to a review | I can thank people or explain a bad day |
| US-10 | guide | get verified | tourists trust my profile |
| US-11 | admin | approve or reject verification with a note | guides know why they were rejected |
| US-12 | admin | see revenue by month and bookings per guide | I can see how the platform is doing |
