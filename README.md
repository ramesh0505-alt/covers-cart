# CoversCart

A full-stack storefront for browsing and purchasing phone cases and accessories. The repository is organized as an npm workspace with separate customer frontend, administration app, and backend packages. The frontend source includes product browsing, cart, account, authentication, and wishlist flows, with Supabase integration.

## Repository layout

- `frontend/` — customer storefront
- `admin/` — administration interface
- `backend/` — API service
- `supabase_schema.sql` and related SQL files — database setup and policy references

## Requirements and setup

Use a current Node.js release and npm. Install workspace dependencies from the repository root:

```bash
npm install
```

Each workspace has its own scripts. Inspect `frontend/package.json`, `admin/package.json`, and `backend/package.json` for the available `dev`, `build`, and service commands. Configure the required Supabase and service environment variables from `.env.example` before starting connected features. Keep real credentials in local environment files or deployment secrets; do not commit them.

## Deployment and data safety

Configure database schema, row-level security, storage, and backend environment variables for your own Supabase project before production use. The SQL files are project configuration references and should be reviewed against the target project before applying. Product names, logos, and product imagery may have separate owners; the MIT license applies to original source code and documentation only.
