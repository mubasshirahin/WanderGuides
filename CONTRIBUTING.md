# Contributing to WanderGuides

Thanks for helping improve WanderGuides. This guide covers how to set up the project, make a change and get it merged.

## Setup

Follow [Getting started](README.md#getting-started) to install Node.js 22+, SQL Server, the dependencies, the schema, migrations and demo data.

## Workflow

1. Open or pick an issue, so the change is discussed first.
2. Create a branch from `main`: `feature/<short-name>`, `fix/<short-name>` or `docs/<short-name>`.
3. Make focused commits with clear messages, for example `Add blocked-date check to custom bids`.
4. Run the checks locally:

   ```bash
   npm --prefix server test
   npm --prefix client run build
   ```

5. Open a pull request and fill in the template.
6. **CI must pass** before a pull request is merged. The workflow builds the client, runs the server tests on Node 22 and 24, and applies the schema, migrations and seed to a fresh SQL Server 2022 container.
7. At least one other team member reviews the pull request.

## Code guidelines

- **Server**: ES modules, `async` controllers wrapped in `asyncHandler`, errors thrown as `AppError(message, status)`.
- **Security**: protected routes use `auth` and `requireRole(...)`; check ownership in the controller; validate bodies with Zod in `middleware/validate.js`; always pass values as `mssql` parameters, never build SQL from strings.
- **Database**: keep `db/schema.sql` and the migration scripts in step, and make migrations safe to run twice (`IF COL_LENGTH(...) IS NULL`, `CREATE OR ALTER`). Tables with triggers need `OUTPUT … INTO @table` instead of a bare `OUTPUT`.
- **Client**: function components, Tailwind classes and the existing `brand` / `ink` colours.
- **Tests**: add a `node --test` case in `server/test/` for every new business rule. Inject fake query functions rather than using a real database.
- **Docs**: update `docs/` when you change a requirement, a table or an endpoint.

## Reporting bugs and security issues

Use the issue templates for bugs and features. Report security problems privately as described in [SECURITY.md](SECURITY.md).
