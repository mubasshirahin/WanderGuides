# 8. Testing and Project Plan

> Part of the [WanderGuides design documentation](README.md)

## 8.1 Automated tests

The server uses Node's built-in test runner (`node --test`), so no test framework needs to be installed. Controllers take their query and transaction functions as parameters, so tests replace the database with small fakes and check both the HTTP result and the SQL that would have run.

```bash
cd server
npm test
```

| File | Tests | What it proves |
| --- | :---: | --- |
| `test/bookingController.test.js` | 11 | Guides can only change their own bookings; tourists can only cancel their own pending or confirmed bookings; payment moves `unpaid → paid` (guide or admin) and `paid → refunded` (admin only); tourists cannot touch payment status; a guide cannot learn another booking's payment state. |
| `test/reviewController.test.js` | 10 | Reviews need a completed booking, one per booking (`403`/`409` with rollback); the insert and the guide average update share one transaction; open reviews need no booking and never overwrite older ones; only tourists can review; reads work for both `Guides.Id` and `Users.Id`; old schemas fall back gracefully. |
| `test/guideController.test.js` | 2 | The directory list combines search, rating, price and an allow-listed sort; default paging is page 1 with 10 results. |
| `test/jwtSecret.test.js` | 2 | Signing fails without a secret; the secret is trimmed. |
| `test/roleMiddleware.test.js` | 2 | An admin-only guard rejects a tourist and accepts an admin. |
| **Total** | **27** | |

CI runs these tests on Node 22 and 24, checks every server file with `node --check`, builds the client, and runs the schema, migrations and seed against a real SQL Server 2022 container (see [6.4](06-architecture.md#64-cicd-pipeline)).

## 8.2 Manual test cases

Run against the seeded demo data (`npm run seed`).

| ID | Scenario | Steps | Expected result |
| --- | --- | --- | --- |
| TC-01 | Register as tourist | Sign up with a new email, role Tourist | Account created, redirected to the tourist dashboard |
| TC-02 | One role per email | Sign up as Guide with an email already used by a tourist | `409` email already exists |
| TC-03 | Admin email reserved | Register with the `ADMIN_EMAIL` address | `403` |
| TC-04 | Explore filters | Explore → location "Sylhet", min rating 4 | Only matching guides, paginated |
| TC-05 | Browse by available date | Browse tours with a date the guide has blocked | That guide's packages are hidden |
| TC-06 | Book a package | As Rafi, book one of Amina's packages for one date | Booking `pending`, guide notified |
| TC-07 | Package needs one date | Book a package with a two-day range | `400` package bookings must be for a single date |
| TC-08 | Double booking | Book the same guide on a date that has a pending booking | `409` guide already booked |
| TC-09 | Blocked date | Guide blocks a date, tourist books it | `409` |
| TC-10 | Confirm and complete | As the guide, confirm then complete the booking | Status changes, tourist notified in real time |
| TC-11 | Late cancel | Tourist cancels a booking starting within 48 h | `400` cancellation closes 48 hours before the tour starts |
| TC-12 | Payment | Guide marks a confirmed booking paid; admin refunds it | `unpaid → paid → refunded` |
| TC-13 | Custom request and bids | Tourist posts a request; two guides bid; tourist accepts one | Request fulfilled, accepted bid creates a `confirmed` booking, other bid rejected |
| TC-14 | Duplicate bid | Same guide bids twice through `/custom-tours/:id/bids` | `409` |
| TC-15 | Chat | Tourist starts a conversation with a guide and sends a message | Guide receives it live and gets a notification |
| TC-16 | Review rules | Review a pending booking; then review a completed one twice | `403`, then success, then `409` |
| TC-17 | Review reply | Guide replies to a review, then edits the reply | Reply shown under the review |
| TC-18 | Verification | Guide sends a 10-character note; then a 30-character note; admin rejects without a note | `400`; request created; `400` |
| TC-19 | Role guard | Tourist calls `GET /api/analytics/monthly-revenue` | `403` |
| TC-20 | Production config | Start with `NODE_ENV=production` and a 10-character `JWT_SECRET` | Server refuses to start |

## 8.3 Requirements traceability matrix

| Requirement | Use case | API | Test |
| --- | --- | --- | --- |
| FR-01, FR-02 | UC1 | `POST /auth/register` | TC-01, TC-02 |
| FR-03 | UC2 | `POST /auth/google` | manual |
| FR-04 | UC1 | `POST /auth/login`, `GET /auth/me` | `jwtSecret.test.js` |
| FR-05 | UC1 | `POST /auth/login` | TC-03 |
| FR-06 | – | `PUT /tourist-profile`, `PUT /tourist-profile/change-password` | manual |
| FR-07 | UC3 | `GET /guides`, `GET /guides/explore` | `guideController.test.js`, TC-04 |
| FR-08, FR-11 | UC4 | `GET /guides/tours/browse`, `POST /guides/tours/:id/view` | TC-05 |
| FR-09, FR-10 | UC12 | `PUT /guides/profile`, `/guide/tours*` | manual |
| FR-12 | UC20 | `POST/PATCH/DELETE /guides` | `roleMiddleware.test.js` |
| FR-13 | UC3 | `GET /guides/top-rated` | manual |
| FR-14 | UC13 | `/guide-availability/*` | TC-09 |
| FR-15, FR-16 | UC5 | `POST /bookings` | TC-06, TC-07, TC-08, TC-09 |
| FR-17 | UC14 | `PATCH /bookings/:id` | `bookingController.test.js`, TC-10 |
| FR-18 | UC6 | `PATCH /bookings/:id`, `PUT /tourist/bookings/:id/cancel` | `bookingController.test.js`, TC-11 |
| FR-19 | UC16, UC22 | `PATCH /bookings/:id/payment-status` | `bookingController.test.js`, TC-12 |
| FR-20 | UC5, UC14 | `GET /bookings` | `bookingController.test.js` |
| FR-21 – FR-24 | UC7, UC8, UC15 | `/custom-tours/*`, `/guide/custom-requests*` | TC-13, TC-14 |
| FR-25, FR-26 | UC10 | `/chat/*`, Socket.IO | TC-15 |
| FR-27 | UC9 | `/tourist/favorites`, `/tourist/saved-guides` | manual |
| FR-28 | UC11 | `POST /reviews`, `POST /guides/:id/reviews` | `reviewController.test.js`, TC-16 |
| FR-29 | UC17 | `PUT /reviews/:id/response` | TC-17 |
| FR-30 | UC18, UC19 | `/guide-verifications/*` | TC-18 |
| NFR-01 – NFR-04, NFR-10 | | middleware, `server.js` | `roleMiddleware.test.js`, TC-19, TC-20 |
| NFR-05, NFR-06 | UC5, UC8 | `POST /bookings`, bid accept | TC-08, TC-13 |
| NFR-09 | | CI workflow | all automated tests |

## 8.4 Project timeline

Built from the commit dates in the repository history.

```mermaid
gantt
    title WanderGuides development timeline (2026)
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Foundation
    Schema, auth, bookings, seed        :done, f1, 2026-08-18, 1d
    Reviews and rating updates          :done, f2, 2026-08-19, 2026-08-31

    section Core features
    UI redesign, explore, browse tours  :done, c1, 2026-09-01, 1d
    Messaging and notifications         :done, c2, 2026-09-01, 2d
    Custom tours and bidding            :done, c3, 2026-09-01, 2d
    Guide tours, blocked dates, analytics :done, c4, 2026-09-02, 1d

    section Hardening
    Tourist dashboard, views, procedures, triggers :done, h1, 2026-09-28, 2d
    Security hardening and pagination   :done, h2, 2026-09-29, 1d
    Setup docs and landing top cities   :done, h3, 2026-09-30, 1d

    section Documentation
    README, design docs, CI/CD          :active, d1, 2026-12-09, 1d
```

## 8.5 Future work

| Area | Idea |
| --- | --- |
| Payments | Integrate a real payment gateway; today payment status is recorded by hand. |
| Real-time requests | Join guide sockets to a `guides` room so `custom_tour:new` reaches them live. |
| Direct offers | Add guide endpoints to list and answer tourist offers stored in `Bids`. |
| Tourist ratings | Expose `GuideReviewsOfTourists` so guides can rate tourists. |
| Google sign-in | Make `Users.PasswordHash` nullable so first-time Google users can be stored. |
| Verification | Secure document upload instead of a text note. |
| Testing | Integration tests against the CI SQL Server container and end-to-end browser tests. |
| Mobile | A responsive PWA or native app for guides on the move. |
