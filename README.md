# Sonic Collective

Website for Sonic Collective: a static-first Astro site (deployed on Vercel)
with server-rendered editorial/admin routes backed by Supabase, plus a YouTube
sync pipeline and an unfinished headless CMS for editorial content.

## Tech stack

- **Astro 7** (`output: 'static'`) with the `@astrojs/vercel` adapter — server
  routes stay enabled for auth/admin/API pages.
- **Supabase** (`@supabase/supabase-js`, `@supabase/ssr`) for the editorial
  backend: auth, database, and private media.
- **Zod** for content/schema validation, **Sharp** for image processing.
- **TypeScript**, run via `tsx` for all scripts.
- **PGlite** (in devDependencies) for local Postgres-in-tests without a real
  Supabase instance.

## Project structure

```
src/pages/        Routes: public pages, admin, api, auth, artists, sessions, watch
src/lib/           Shared app logic
src/content.config.ts  Astro content collections config
scripts/           Build, validation, YouTube sync, and CMS backup/restore tooling
public/            Static assets + client-side gallery/media-upload scripts
supabase/          Local Supabase config and migrations
docs/              Design docs, CMS plan, audits, operations runbook
.github/workflows/ CI: content validation, tests, astro check, build
```

## Local development

Requires Node.js 22.23.4 or newer.

```sh
npm ci
npm run content:validate
npm test
npm run check
npm run build
npm run dev
```

On Windows, `scripts/use-runtime.ps1` can select an optional, gitignored
`.local` Node 22.23.4 runtime; a clean checkout does not include it.

## Environment variables

Copy `.env.example` to `.env.local` and fill in as needed:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` / `SUPABASE_PUBLISHABLE_KEY` | Server-only connection to the separate Sonic Collective Supabase project. |
| `SUPABASE_SECRET_KEY` | Server-only; enables trusted invitations and private image processing. Never expose client-side. |
| `YOUTUBE_API_KEY` | Used only by the YouTube sync scripts (`youtube:sync`, `youtube:hydrate`). |
| `PUBLIC_ANALYTICS_EVENTS_ENABLED` | Set `true` after the Vercel plan supports analytics events, then redeploy. |
| `SITE_URL`, `VERCEL_ENV`, `PUBLIC_INDEXABLE` | Affect canonical URLs and search indexing. CI only needs `SITE_URL`. |

CI (GitHub Actions) runs content validation, tests, `astro check`, and a
production build sequentially on PRs and pushes to `main`, and needs no
secrets or database access.

## Key scripts

| Script | What it does |
|---|---|
| `npm run build` | Astro build, then validates the build output and the generated site output. |
| `npm run build:release` | Build tagged with a release marker (see `CMS_RELEASE_FILE` below). |
| `npm run content:validate` | Validates editorial/content files before build. |
| `npm run youtube:sync` / `youtube:hydrate` | Pull and hydrate YouTube data via `YOUTUBE_API_KEY`. |
| `npm run cms:seed` | Validates and previews editorial seed SQL (dry run by default; `-- --write` writes a local-only SQL file). |
| `npm run cms:backup` / `cms:restore-rehearsal` | Editorial backup/restore tooling — see `docs/CMS-OPERATIONS.md`. |
| `npm test` | Runs `tests/*.test.ts` via `tsx --test`. |

## Status notes (from `docs/CMS-OPERATIONS.md`)

The CMS is an unfinished editorial tool: editing or approving a record does
not publish it, and public content currently falls back to repository files.
Deployment integration for the CMS release pipeline is implemented for local
validation but unverified against a live, accessible Vercel project. Treat
anything described as "backup/restore" in `docs/` as an unrehearsed procedure,
not a verified safety net, until it has actually been run against a
non-production copy.

See `docs/CMS-OPERATIONS.md` for the full setup, build/deploy, and incident
response notes.
