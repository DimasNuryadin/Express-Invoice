# Express-Invoice (Archived)

> **Status: Archived / Read-Only**
>
> This repository has been **migrated and superseded** by the unified monorepo:
> **https://github.com/DimasNuryadin/Invoice-Management-V2** *(currently private — located under `apps/api`)*

---

## Security Notice

**Do not deploy this legacy repository to production.** It is preserved purely for historical reference. Known issues fixed in **Invoice Management V2** include:

- String-interpolated SQL queries replaced with 100% parameterized `mysql2/promise` queries and escaped `LIKE` patterns.
- Direct password comparison replaced with normalized email lookup and `bcryptjs` hash verification.
- Overbroad JWT payload signing (`SELECT *`) replaced with opaque SHA-256 hashed server-side sessions in MySQL with CSRF protection and login rate limiting.
- Missing organization/role authorization replaced with a 5-role RBAC permission matrix (`owner`, `admin`, `finance`, `staff`, `viewer`) strictly scoped per organization.
- Independent partial writes replaced with atomic transactions, `FOR UPDATE` sequential invoice numbering, idempotency keys, and audited reversals.
- Unrestricted CORS and raw database error responses replaced with strict origin allowlists, `helmet`, Zod validation, and central redacted error middleware.
- Legacy SQL dump (`invoice.sql`), tracked `node_modules/`, and old lockfiles were removed from the V2 working tree.
- Upgraded from Express `4.18` / `mysql2 2.3` (CommonJS JS) to Express `5.3.0` / `mysql2 3.27.0` / TypeScript `5.9` strict on Node `24` LTS.

## What This Repo Was

The legacy **Express.js + MySQL** REST API for the Invoice Management System:
- `/users` login & contact mail routes
- `/invoices` CRUD and company search
- `/descriptions` line items
- `/down_payments` down payment entries

## Current Development

All active development, migrations, tests, and documentation now happen in **Invoice-Management-V2**:
- Backend: `apps/api`
- Frontend: `apps/web`
- Database schema, migrations & reconciliation CLI: `packages/database`
