# Security Policy

## Supported versions

Only the latest code on the `main` branch receives security fixes.

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Report it privately through [GitHub security advisories](https://github.com/mubasshirahin/WanderGuides/security/advisories/new). Include:

- what the problem is and where it is (file, endpoint or page)
- steps to reproduce, or a proof of concept
- the impact you expect (for example, reading another user's bookings)

We aim to reply within a week and will credit you in the fix unless you prefer otherwise.

## Scope

In scope: the Express API, the Socket.IO server, the React client, the SQL scripts and the CI/CD workflow.

Out of scope: the demo accounts in `server/scripts/seed.js` (they are for local development only), denial-of-service by volume, and issues in third-party services such as Google sign-in.

## Security measures in the code

- Passwords hashed with bcrypt; JWTs signed with a secret that must be at least 32 characters in production
- Role checks on every protected route, plus ownership checks in controllers
- Zod validation that rejects unknown fields, and parameterized SQL for every query
- CORS limited to `CLIENT_ORIGIN`, plus `X-Frame-Options`, `X-Content-Type-Options` and `Referrer-Policy` headers
- Internal error details hidden in production

See [docs/06-architecture.md](docs/06-architecture.md#65-security-design) for the full security design.
