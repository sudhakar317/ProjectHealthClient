# CLAUDE.md — ProjectHealthClient (clinic web client)

The product goal, rules, known gaps and phased roadmap live in the backend repository and apply
here too. With both repos checked out side by side, they are imported below:

@../ProjectHealth/CLAUDE.md

If the sibling folder is missing, read them on GitHub (branch `v2_hotfix`):
[CLAUDE.md](https://github.com/sudhakar317/ProjectHealth/blob/v2_hotfix/CLAUDE.md) and
[rules.md](https://github.com/sudhakar317/ProjectHealth/blob/v2_hotfix/rules.md). The frontend
rules are `rules.md` sections 6 and 7.

## Commands

```bash
npm ci
npm run dev        # http://localhost:5173, proxies /api, /oauth2, /login, /logout to the backend
npm test           # Vitest + Testing Library
npm run typecheck
npm run build      # typecheck, then the production bundle in dist/
```

Point the dev proxy at another backend with `BACKEND_URL=http://host:8080 npm run dev`. In
production, `vercel.json` rewrites the same paths to the Render backend so both share one origin.

## Code map

```
src/
  api/              fetch wrappers only; client.ts adds credentials, the X-XSRF-TOKEN header, 401 handling
  auth/             AuthContext (current user from /api/me)
  components/ui/    shadcn components (do not edit)
  components/       AppLayout, PageHeader, ErrorBoundary, ThemeToggle
  features/<name>/  per-feature components and Zod schemas (admin, patients, visits)
  pages/            one lazy-loaded page per route (App.tsx)
  lib/              datetime, errors, useDebounce, utils
```

## Conventions to follow

- Server state with TanStack Query; API calls only through `src/api/`; forms with React Hook Form + Zod.
- Mirror server validation in Zod so errors show inline, but the server stays the authority.
- Show routes by role in `App.tsx` to match the server's role rules; never rely on the client for access control.
- Every data screen handles loading, empty and error states.
- Dates: use `lib/datetime` helpers (`todayLocal`), never `toISOString()` for a calendar date.
- New feature for a roadmap phase: add `src/api/<feature>.ts`, `src/features/<feature>/`, a page, and
  tests for its forms and key flow.

## Client-side gaps to know

- No test yet for the create-patient form (`rules.md` §7 asks for one).
- When the backend adds `@Version` (Phase 0), show a clear "this record was changed, reload" message on 409.
- New roles (NURSE, RECEPTIONIST) need nav and route rules in `App.tsx` and `AppLayout`; a
  receptionist must never see clinical notes.
