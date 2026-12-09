# 7. REST API Reference

> Part of the [WanderGuides design documentation](README.md)

Base URL: `/api`. JSON in and out. **79 endpoints** across 14 routers, plus a Socket.IO channel.

## 7.1 Conventions

| Topic | Rule |
| --- | --- |
| Authentication | `Authorization: Bearer <JWT>`. Tokens are signed with `JWT_SECRET` and expire after 7 days. |
| Roles | `tourist`, `guide`, `admin`. Checked by `requireRole(...)`; ownership is checked inside controllers. |
| Validation | Zod schemas in `middleware/validate.js`. Bodies with unknown fields are rejected (`.strict()`). |
| Error format | `{ "ok": false, "message": "...", "errors": [{ "field": "...", "message": "..." }] }`. `errors` appears on validation failures. |
| Status codes | `400` invalid input or rule broken · `401` missing or bad token · `403` wrong role or not the owner · `404` not found · `409` conflict (duplicate, already processed, dates taken) · `500` server error (message hidden in production). |
| Money | Prices are stored as decimals and shown in BDT by the client. |

**Auth column:** 🌐 public · 🔑 any signed-in user · otherwise the allowed roles.

## 7.2 Auth `/api/auth`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/health` | 🌐 | | Runs `SELECT 1` against the database. |
| POST | `/register` | 🌐 | `fullName`, `email`, `password` (≥6), `role` (`tourist`/`guide`), optional `phone`, `avatarUrl`, `bio` | `409` email already exists · `403` admin email reserved |
| POST | `/login` | 🌐 | `email`, `password`, optional `role` | `401` invalid credentials. The admin signs in here with the env credentials. |
| POST | `/google` | 🌐 | `credential` (Google token), `role` for new users | Verifies the token with Google; one role per email. |
| GET | `/me` | 🔑 | | Current user from the token. `404` user not found |

## 7.3 Guides `/api/guides`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/` | 🌐 | `q`, `minRating` (0–5), `maxPrice`, `sort` (`price_asc`/`price_desc`/`rating`), `page`, `limit` (≤100) | Directory list. |
| GET | `/explore` | 🌐 | `location`, `keyword`, `minPrice`, `maxPrice`, `minRating`, `sort` (`rating`/`price_asc`/`price_desc`/`reviews`/`newest`), `page`, `pageSize` (≤48) | Explore page with pagination. |
| GET | `/tours/browse` | 🌐 | `location`, `keyword`, `category`, `minPrice`, `maxPrice`, `difficulty`, `minRating`, `availableDate` (YYYY-MM-DD), `sort`, `page`, `pageSize` (≤100) | Active tour packages. `availableDate` hides blocked or booked guides. |
| POST | `/tours/:tourId/view` | 🌐 | | Increments the package view counter. |
| GET | `/tours/:tourId/availability` | 🌐 | `date` | Whether the guide is free on that date. |
| GET | `/top-rated` | 🌐 | `minReviews` | Cities ranked with `GROUP BY … HAVING`. |
| GET | `/:id` | 🌐 | | Guide with reviews. `404` |
| GET | `/:id/reviews` | 🌐 | | Reviews of one guide. |
| POST | `/reviews` | tourist | `guideId`, `rating` (1–5), `comment` | Open review (no booking). |
| POST | `/:id/reviews` | tourist | `rating` (1–5), `comment` | Open review for guide `:id`. |
| POST | `/` | guide, admin | `fullName`, `email`, `city`, `ratePerDay`, … | Create a directory entry. |
| PATCH | `/:id` | guide, admin | listing fields | Update a directory entry. |
| PUT | `/profile` | guide | `avatarUrl` (http/https), `bio`, `city`, `specialties`, `languages`, `hourlyRate`, `dailyRate` | Update own listing. |
| DELETE | `/:id` | admin | | Delete a directory entry. |

## 7.4 Guide workspace `/api/guide`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/dashboard` | guide | | Stats, upcoming bookings, earnings. |
| POST | `/tours` | guide | `title`, `location`, `price`, duration (1–240 h), group size (1–50), optional `imageUrl` (http/https) | Create a tour package. |
| PUT | `/tours/:tourId` | guide | same as create | `403` not your tour |
| GET | `/my-tours` | guide | | Own packages. |
| GET | `/tours/:tourId/responses` | guide | | Bookings for one package. |
| PUT | `/tours/:tourId/toggle` | guide | | Activate or pause a package. |
| DELETE | `/tours/:tourId` | guide | | Delete own package. |
| GET | `/custom-requests` | guide | | Open custom tour requests. |
| POST | `/custom-requests/:requestId/bid` | guide | `offeredPrice`, `message` | Creates a bid, or updates the guide's existing bid on that request. |
| GET | `/notifications` | guide | | Guide notifications. |
| PUT | `/notifications/:id/read` | guide | | Mark one as read. `404` |

## 7.5 Guide availability `/api/guide-availability`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/` | guide | | Own blocked dates. |
| POST | `/block` | guide | `dates` array, optional `reason` | Block one or more dates. `400` dates array is required |
| DELETE | `/unblock/:date` | guide | | Unblock one date. |
| DELETE | `/clear` | guide | | Remove all blocked dates. |

## 7.6 Bookings `/api/bookings`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/` | tourist, guide, admin | `status` | Own bookings (all for admin), from `vw_BookingDetails`. `400` invalid status filter |
| POST | `/` | tourist | `guideId` or `tourId`, `startDate`, `endDate`, `groupSize` (1–50, default 1), `notes` (≤500) | Price is computed on the server. `409` guide already booked · `400` package bookings must be one date, group too large · `404` package unavailable |
| POST | `/direct` | tourist | same as above | Same handler as `POST /`. |
| PATCH | `/:id` | tourist, guide | `status` | Guide: `pending → confirmed/cancelled`, `confirmed → completed`. Tourist: cancel only, up to 48 h before start. `403` not your booking |
| PATCH | `/:id/payment-status` | guide, admin | `paymentStatus` (`paid`/`refunded`) | Guide marks own booking paid (confirmed or completed). Admin can also refund paid bookings. `409` status changed meanwhile |

## 7.7 Custom tours `/api/custom-tours`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| POST | `/` | tourist | `title`, `destination`, `startDate`, `endDate`, `groupSize` (1–50), `budget` (≥0), `description` | Emits `custom_tour:new`. |
| GET | `/` | guide, admin | `destination`, `minBudget`, `maxBudget`, `page`, `pageSize` | Open requests. |
| GET | `/my-requests` | tourist | | Own requests with bid counts. |
| PUT | `/:id/cancel` | tourist | | Cancel own open request; open bids are rejected. `403` not yours · `409` already processed |
| GET | `/:id` | 🔑 | | Request with its bids. |
| POST | `/:id/bids` | guide | `offeredPrice` (≥0), `proposalMessage` | `409` you already bid · `400` request no longer open |
| PUT | `/bids/:bidId/accept` | tourist | | One transaction: request fulfilled, bid accepted, other bids rejected, confirmed booking created. `403` · `409` already processed |
| PUT | `/bids/:bidId/decline` | tourist | | Decline one bid. |

## 7.8 Direct offers `/api/bids`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| POST | `/create` | tourist | `guideId`, `offeredPrice`, `startDate`, `endDate`, `message` | Stores a tourist's price offer to a guide in `Bids`. There is no endpoint yet for the guide to list or answer these offers. |

## 7.9 Reviews `/api/reviews`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| POST | `/` | tourist | `bookingId`, `rating` (1–5), `comment` | Completed bookings only. `403` not completed · `409` already reviewed |
| POST | `/guide` | tourist | `guideId`, `rating` (1–5), `comment` | Open review without a booking. |
| GET | `/pending-reviews` | 🔑 | | Completed bookings not reviewed yet. |
| GET | `/me` | 🔑 | | Reviews the user has written. |
| GET | `/user/:userId` | 🌐 | `page`, `limit` (≤50) | Reviews received by a user. |
| PUT | `/:reviewId/response` | guide | `response` (1–1000 chars) | Reply to, or edit the reply on, a review of your listing. |

## 7.10 Tourist `/api/tourist`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/dashboard` | 🔑 | | Trips, requests, stats. |
| GET | `/favorites` | tourist | | Saved tour packages. |
| PUT | `/favorites/:tourId` | tourist | | Save a package. |
| DELETE | `/favorites/:tourId` | tourist | | Unsave. |
| GET | `/saved-guides` | tourist | | Saved guides. |
| PUT | `/saved-guides/:guideId` | tourist | | Save a guide. |
| DELETE | `/saved-guides/:guideId` | tourist | | Unsave. |
| GET | `/notifications` | tourist | | Tourist notifications. |
| PUT | `/notifications/:id/read` | tourist | | Mark one as read. |
| PUT | `/bookings/:id/cancel` | 🔑 | | Cancel own booking. `400` cancellation closes 48 hours before the tour starts |

## 7.11 Tourist profile `/api/tourist-profile`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/me` | 🔑 | | Own profile. |
| PUT | `/` | 🔑 | `fullName`, `phone`, `avatarUrl`, `bio`, `city`, `country`, `languages`, `travelInterests`, `emergencyContactName`, `emergencyContactPhone` | Update own profile. |
| PUT | `/change-password` | 🔑 | `currentPassword`, `newPassword` (≥6) | `401` current password is incorrect |
| GET | `/:userId` | 🌐 | | Public profile. |

## 7.12 Chat `/api/chat`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/conversations` | 🔑 | | Conversations with last message and unread count. |
| GET | `/messages/:conversationId` | 🔑 | `limit` (1–100, default 50), `before` (message ID) | History; marks messages read. `404` conversation not found · `403` not a participant |
| POST | `/conversations/start` | 🔑 | `otherUserId` | Finds or creates a conversation. `400` cannot chat with yourself |

## 7.13 Verification `/api/guide-verifications`

| Method | Path | Auth | Body / query | Notes and errors |
| --- | --- | --- | --- | --- |
| GET | `/me` | guide | | Own latest request. |
| POST | `/` | guide | `requestNote` (20–2000 chars) | `409` already verified or a request is pending |
| GET | `/` | admin | `status` (default `pending`) | Review queue. |
| PUT | `/:id/review` | admin | `status` (`approved`/`rejected`), `adminNote` (required to reject) | Approve sets the guide's verified flag. `404` pending request not found |

## 7.14 Analytics `/api/analytics` (admin only)

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/guide-booking-summary` | Bookings and earnings per guide (`vw_GuideEarnings`). |
| GET | `/user-guide-match` | Which tourists booked which guides. |
| GET | `/city-specialty-matrix` | Guide counts by city and specialty. |
| GET | `/monthly-revenue` | Revenue by month (`vw_MonthlyRevenue`). |

## 7.15 Socket.IO events

Clients connect to `/socket.io` with `auth: { token }`. The server verifies the JWT, then puts the socket in a room named after the user ID.

| Direction | Event | Payload | Sent when |
| --- | --- | --- | --- |
| client → server | `send_message` | `{ conversationId, messageText }` with an ack callback | User sends a chat message. |
| server → client | `receive_message` | message row | The other participant gets a message. |
| server → client | `notification:new` | tourist notification row | New message for a tourist, or a guide changes a tourist's booking. |
| server → client | `guide_notification:new` | guide notification row | New message for a guide. |
| server → client | `custom_tour:new` | `{ request }` | A tourist posts a request (sent to the `guides` room). |
| server → client | `custom_tour:bid_received` | bid and request info | A guide bids on the tourist's request. |
| server → client | `custom_tour:bid_accepted` | bid and booking info | The tourist accepts this guide's bid. |
| server → client | `custom_tour:bid_rejected` | bid info | Another bid was accepted. |
| server → client | `custom_tour:bid_declined` | bid info | The tourist declines this bid. |
| server → client | `custom_tour:request_cancelled` | request info | The tourist cancels a request this guide bid on. |

> [!NOTE]
> Sockets currently join only their own user room, so `custom_tour:new` (sent to the `guides` room) is not received by anyone yet. Guides see new requests when they load the list.
