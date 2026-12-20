# Aphrodate

Luxury personalized memory-gifting website built with React, TypeScript, Vite, GSAP, and a Cloudflare Worker backend.

## Project stages

- **Stage 1–2:** Existing public frontend preserved; Cloudflare Worker API, D1 migration, private R2 integration, administrator authentication, and read-only QR-token API.
- **Stage 3:** Integrated `/admin` dashboard for managing memories, private viewing links, uploaded media, and three homepage image slots. See `docs/ADMIN-DASHBOARD-STAGE3.md`.
- **Stage 4:** Customer-facing `/memory/:token` page and public homepage API integration (not yet implemented).

## Requirements

- Node.js 20.19+ or 22.12+
- npm
- Existing Cloudflare resources only when you explicitly choose to configure/deploy: Worker `aphrodate-api`, D1 `aphrodate-db` (binding `DB`), R2 `memory-files2` (binding `MEMORY_FILES`).

## Install and run locally

```bash
npm install
npm run typecheck
npm run dev
```

The Vite development server alone does not connect to the Worker API. For integrated local Worker development, configure local-only `.dev.vars`, apply the migration to a local disposable D1 database, build, then run `npx wrangler dev`. Read `docs/WORKER-SETUP.md` and `docs/ADMIN-DASHBOARD-STAGE3.md` first.

## Tests

```bash
npm run typecheck
npm run test:worker
npm run test:qr
python3 tests/migration-smoke.py
```

The Worker smoke tests use in-memory D1/R2 doubles. They do not establish connectivity to your Cloudflare account. No remote deployment or migration is performed by these commands.

## Safety

- Do not commit `.dev.vars` or expose Worker secrets in frontend code.
- There is no public administrator registration route.
- QR URLs are read-only bearer links; regenerate or revoke them if they are shared unintentionally.
- Never run a remote migration or deployment unless you explicitly approve it.
