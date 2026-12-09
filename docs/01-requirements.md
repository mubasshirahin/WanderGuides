# 1. Software Requirements Specification

> Part of the [WanderGuides design documentation](README.md)

## 1.1 Problem statement

Bangladesh has a lot to see, from Old Dhaka's lanes to Sylhet's tea gardens and the coast at Cox's Bazar, but hiring a local guide is still informal:

- Travellers find guides through hotel desks, friends or social media posts, with no way to compare them.
- Prices are negotiated case by case, and it is unclear what a day with a guide costs.
- There is no shared calendar, so a guide can be double-booked or unavailable on the chosen date.
- Reviews are scattered or missing, so there is no record of who is reliable.
- A traveller with a specific plan (dates, group size, budget) has no easy way to ask several guides for an offer.

## 1.2 Proposed solution

**WanderGuides** is a web platform where guides publish profiles and tour packages and tourists book them.

| Principle | How the system supports it |
| --- | --- |
| **Clear prices** | Guides set a daily and hourly rate, and every package has a fixed price in BDT. A booking's total is the package price, or the daily rate × days. |
| **Real availability** | Guides block dates on a calendar. A booking is refused when it overlaps a blocked date or another pending or confirmed booking. |
| **Choice** | Tourists can book a listed package, book a guide directly, or post a custom tour request and compare bids. |
| **Trust** | Guides can be verified by an admin, and tourists rate guides after a completed tour. |
| **Direct contact** | Tourists and guides chat in real time, and both receive in-app notifications. |

## 1.3 Scope

**In scope:** tourist, guide and admin accounts; Google sign-in; the guide directory and tour packages; search, filters and pagination; direct and package bookings; availability calendars; custom tour requests and bids; saved tours and guides; real-time chat; notifications; reviews and guide responses; guide verification; manual payment tracking; admin analytics.

**Out of scope (current version):** online card or mobile-wallet payment (payment status is recorded by hand), photo uploads (images are linked by URL), guides reviewing tourists through the API (the table exists, see [8.5](08-testing-and-project-plan.md#85-future-work)), and native mobile apps.

## 1.4 Stakeholders and actors

| Actor | Description | How they authenticate |
| --- | --- | --- |
| **Guest** | Any visitor who is not signed in | — |
| **Tourist** | A local or international traveller | Email and password, or Google, with role `tourist` |
| **Guide** | A local guide offering tours | Email and password, or Google, with role `guide` |
| **Admin** | The platform operator | `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the server environment |
| **Google** | External OAuth provider | Returns the user's profile for an access token |

## 1.5 Functional requirements

### Authentication and accounts
| ID | Requirement | Actor |
| --- | --- | --- |
| FR-01 | The system shall let a guest register as **Tourist** or **Guide** with a full name, email and a password of at least 6 characters. | Guest |
| FR-02 | Registering as a guide shall automatically create an empty guide listing linked to the account. | System |
| FR-03 | The system shall support **Google sign-in** for tourists and guides, creating the account on first use or linking it to an existing account with the same email and role. | Guest |
| FR-04 | The system shall issue a **JWT valid for 7 days** on register and login and return the current user on `GET /auth/me`. | All |
| FR-05 | The admin shall sign in with the credentials from the server environment; the admin row is created on the first admin login. | Admin |
| FR-06 | Tourists shall be able to edit their profile (bio, city, country, languages, travel interests, emergency contact) and change their password. | Tourist |

### Guide directory and tour packages
| ID | Requirement | Actor |
| --- | --- | --- |
| FR-07 | Guests shall be able to explore guides by location, keyword, price range and minimum rating, sorted by rating, price, review count or newest, 12 per page by default. | All |
| FR-08 | Guests shall be able to browse tour packages by location, keyword, category, difficulty, price, rating and an available date. | All |
| FR-09 | Guides shall be able to edit their own listing: photo URL, bio, city, specialties, languages, hourly and daily rate. | Guide |
| FR-10 | Guides shall be able to create, edit, pause/resume and delete tour packages with a title, location, price, duration (1–240 hours), maximum group size (1–50), category, difficulty, meeting point, highlights, inclusions and itinerary. | Guide |
| FR-11 | The system shall count views of each tour package. | System |
| FR-12 | Admins shall be able to create, edit and delete guide directory entries. | Admin |
| FR-13 | The landing page shall show top cities by guide rating using a `GROUP BY … HAVING` aggregate. | System |

### Availability and bookings
| ID | Requirement | Actor |
| --- | --- | --- |
| FR-14 | Guides shall be able to block and unblock calendar dates. | Guide |
| FR-15 | Tourists shall be able to book a guide for a date range, or a tour package for a single date with a group size up to the package maximum. | Tourist |
| FR-16 | The system shall **reject a booking** that overlaps a blocked date or another `pending`/`confirmed` booking of the same guide. | System |
| FR-17 | Guides shall be able to confirm or decline a pending booking and mark a confirmed booking completed. | Guide |
| FR-18 | Tourists shall be able to cancel a pending or confirmed booking until 48 hours before it starts. | Tourist |
| FR-19 | Guides shall be able to mark a confirmed or completed booking as **paid**; admins shall be able to mark a paid booking as **refunded**. | Guide, Admin |
| FR-20 | Each role shall see only its own bookings; admins see all bookings. | All |

### Custom tours and bids
| ID | Requirement | Actor |
| --- | --- | --- |
| FR-21 | Tourists shall be able to post a custom tour request with a title, destination, dates, group size (1–50), budget and description. | Tourist |
| FR-22 | Guides shall be able to browse open requests (filter by destination and budget, paginated) and place one bid per request, which they can revise while the request is open. | Guide |
| FR-23 | Tourists shall be able to accept one bid, which fulfils the request, rejects other bids and creates a **confirmed** booking, all in one transaction. | Tourist |
| FR-24 | Tourists shall be able to decline a bid or cancel an open request, which rejects its pending bids. | Tourist |

### Communication, reviews and trust
| ID | Requirement | Actor |
| --- | --- | --- |
| FR-25 | Tourists and guides shall be able to start a conversation with each other and exchange messages in real time. | Tourist, Guide |
| FR-26 | The system shall notify tourists of booking changes and guide messages, and guides of new bookings, requests and tourist messages. | System |
| FR-27 | Tourists shall be able to save tours and guides to favourites. | Tourist |
| FR-28 | Tourists shall be able to review a **completed** booking once, or leave an open review on a guide from the explore page; the guide's average rating shall update. | Tourist |
| FR-29 | Guides shall be able to reply to reviews about them (1–1000 characters) and edit the reply later. | Guide |
| FR-30 | Guides shall be able to request verification with a 20–2000 character note; admins approve or reject it (a rejection needs a note), which sets the guide's verified badge. | Guide, Admin |

Admins can also read four analytics reports (guide booking summary, user–guide match, city × specialty matrix and monthly revenue).

## 1.6 Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Passwords are hashed with bcrypt (cost 10); tokens are signed JWTs. |
| NFR-02 | Security | In production the API refuses to start without a `JWT_SECRET` of at least 32 characters, an admin password of at least 12 characters, HTTPS `CLIENT_ORIGIN` values and explicit SQL Server settings. |
| NFR-03 | Security | Every SQL statement uses bound parameters through the `mssql` driver. |
| NFR-04 | Security | CORS is limited to `CLIENT_ORIGIN`; responses set `X-Content-Type-Options`, `X-Frame-Options: DENY` and a strict `Referrer-Policy`; JSON bodies are capped at 1 MB. |
| NFR-05 | Integrity | Booking creation runs in a `SERIALIZABLE` transaction with `UPDLOCK, HOLDLOCK` to prevent double-booking under concurrent requests. |
| NFR-06 | Integrity | Status changes use conditional updates (`WHERE Status = 'pending'`) so two parallel requests cannot both succeed. |
| NFR-07 | Usability | Errors are returned as `{ ok: false, message, errors? }` with field-level validation messages. |
| NFR-08 | Performance | List endpoints are paginated and indexed on foreign keys, status and date columns. |
| NFR-09 | Maintainability | Business rules are covered by `node --test` unit tests with injected query functions, run in CI on Node 22 and 24. |
| NFR-10 | Privacy | Internal error details are hidden from clients when `NODE_ENV=production`. |

## 1.7 Business rules

| ID | Rule | Enforced in |
| --- | --- | --- |
| BR-01 | An email belongs to exactly one role; signing in with another role is refused. | `authController` |
| BR-02 | The admin email cannot be registered or used with Google sign-in. | `authController` |
| BR-03 | A guide cannot be booked on a blocked date. | `bookingController.createBooking`, `sp_CreateBooking` |
| BR-04 | A guide cannot have two `pending`/`confirmed` bookings on overlapping dates. | `bookingController.createBooking`, `sp_CreateBooking` |
| BR-05 | A tour package booking covers a single date and a group size between 1 and the package maximum. | `bookingController.createBooking` |
| BR-06 | Booking total = package price, or the guide's daily rate × number of days (inclusive). | `bookingController.createBooking` |
| BR-07 | Guides move bookings `pending → confirmed → completed`, or `pending → cancelled`. | `bookingController.updateBookingStatus` |
| BR-08 | Tourists may only cancel, only their own bookings, and only up to 48 hours before the start date. | `bookingController`, `touristController`, `vw_BookingDetails.CanCancel` |
| BR-09 | Payment moves `unpaid → paid` (guide or admin, booking confirmed or completed) and `paid → refunded` (admin only); cancelled bookings cannot change payment status. | `bookingController.updatePaymentStatus` |
| BR-10 | A guide holds at most one bid per custom tour request, and only on open requests; bidding again from the guide workspace revises it. | `customTourController.createBid`, `guideTourController.submitBid` |
| BR-11 | Only the request owner can accept or decline a bid, and only while the request is open and the bid pending. | `customTourController` |
| BR-12 | Accepting a bid fulfils the request, rejects the other pending bids and creates a confirmed booking at the offered price. | `acceptBid`, `sp_AcceptBid` |
| BR-13 | A booking-based review requires a completed booking owned by the tourist, and only one per booking. | `reviewController.createReview`, `UQ_Reviews_Booking` |
| BR-14 | A guide's rating is the average of all their reviews. | `trg_Reviews_AfterInsert`, `reviewController` |
| BR-15 | A guide can have only one pending verification request, and cannot request again once verified. | `guideVerificationController`, `UX_GuideVerificationRequests_Pending` |
| BR-16 | Chat is only between a tourist and a guide, never with yourself or someone of the same role. | `chatController.startConversation` |
