# sidepage

**A publishing house in a single Next.js app: memoir and fiction released as immutable, dated editions, read in a reader built for long attention, and writable by AI agents over MCP.**

[![ci](https://github.com/myselfshravan/sidepage/actions/workflows/ci.yml/badge.svg)](https://github.com/myselfshravan/sidepage/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

**Live:** https://sidepage.vercel.app

Anyone can sign up to read. Approved authors write and publish in the **studio**. Every piece is
sealed as an immutable edition with a content hash, dates that mean what they say, and a full
event history, then served through themed readers: warm ivory for memoir, cinematic charcoal for
fiction.

## What it does

- 📚 **Editions, not posts.** DRAFT → REVIEW → SCHEDULED → PUBLISHED → ARCHIVED on a pure state machine. Publishing seals a hashed, immutable edition; republishing adds a new one and keeps the old.
- 🕰️ **Honest dates.** "Originally written" partial dates, digitised dates and backdated publication in the author's time zone, recorded separately from when the code actually ran.
- ✍️ **A real writing studio.** Tiptap editor with footnotes, scene breaks, autosave with conflict detection, revisions with preview and restore, chapters, scheduling, personas.
- 📖 **A reader for long attention.** Typeface, size, spacing and light/dark applied before first paint; progress, resume, bookmarks, table of contents, full screen, fiction content-warning gates.
- 🤖 **Agents can publish.** A local stdio MCP server lets Claude (or any MCP client) draft, revise and publish through the same services and ownership checks as the studio.
- 🎁 **Private sharing.** Secret links, gift links with a dedication page, and chapter comments.
- 🔒 **Locked down by default.** Deny-all Firestore rules, no client database access, httpOnly session cookies, CSRF origin checks, rate limits, CSP, keyless Workload Identity credentials.

## Why it's cool

Most blogging stacks treat writing as mutable rows. sidepage treats it like a press does:
a publication has editions, an edition never changes, and a date is a fact. The publishing
engine is two-phase and race-proof (concurrent publishes collide on a deterministic edition id,
one wins), long chapters split across parts, and late cron runs still date work at its intended
time. And the whole thing is agent-native: point Claude Code at the MCP server and it writes and
ships chapters under your persona, with every rule still enforced server-side.

## How it works

```mermaid
flowchart LR
    R[Reader browser] -->|public pages, cached| N[Next.js 16 on Vercel]
    S[Author in studio] -->|server actions| N
    A[AI agent] -->|stdio MCP| M[sidepage MCP server]
    M -->|token auth /api/v1| N
    G[GitHub Actions<br/>every 15 min] -->|/api/cron/publish-due| N
    N --> D[src/domain<br/>pure lifecycle + manuscript rules]
    N --> SV[src/server/services<br/>Zod + transactions]
    SV -->|Admin SDK only| F[(Firestore<br/>works, chapters, sealed editions)]
    N --> P[src/server/read/public.ts<br/>'use cache' read model]
    P --> F
    N --> AU[Firebase Auth<br/>session cookies]
```

Deep dives: [architecture](docs/ARCHITECTURE.md), [data model](docs/DATA_MODEL.md),
[security](docs/SECURITY.md), [agents and MCP](docs/AGENTS.md).

## Quickstart

Requirements: Node 24, pnpm 10, Java 21 (for the Firebase emulators). No cloud account needed.

```bash
git clone https://github.com/myselfshravan/sidepage.git && cd sidepage
pnpm install
cp .env.example .env.local   # emulator defaults work as-is
pnpm emulators               # terminal 1: Auth, Firestore, Storage (UI on :4000)
pnpm seed                    # terminal 2: sample authors and publications
pnpm dev                     # http://localhost:3000
```

---

## Docs

- Product: [docs/PRD.md](docs/PRD.md)
- Architecture: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Data model: [docs/DATA_MODEL.md](docs/DATA_MODEL.md)
- Security: [docs/SECURITY.md](docs/SECURITY.md)
- Deployment: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)
- Roadmap and decisions: [docs/ROADMAP.md](docs/ROADMAP.md), [docs/DECISIONS.md](docs/DECISIONS.md)
- Agents and MCP: [docs/AGENTS.md](docs/AGENTS.md)
- Where things stand: [PROJECT_STATUS.md](PROJECT_STATUS.md)

## Stack

Next.js 16 (App Router, Cache Components), React 19, TypeScript (strict), Tailwind CSS 4, Tiptap 3, Firebase Auth, Cloud Firestore and Storage (Admin SDK on the server only), Zod, PostHog, Vitest, Playwright, GitHub Actions, Vercel.

## Run it locally

Requirements: Node 24, pnpm 10, Java 21 (for the Firebase emulators).

```bash
pnpm install
cp .env.example .env.local        # emulator defaults work as-is

pnpm emulators                    # terminal 1: Auth, Firestore, Storage emulators (UI on :4000)
pnpm seed                         # terminal 2: author account + sample publications
pnpm dev                          # http://localhost:3000
```

Seeded accounts (password `sidepage-local-only`): `admin@`, `mira@` (author), `theo@` (author), `reader@sidepage.test`. Seed data is placeholder text and refuses to run against a real project. Make yourself an admin on a real project with `pnpm grant-admin <email>` after signing in once.

## Tests

| Command | What it runs | Needs |
|---|---|---|
| `pnpm typecheck` / `pnpm lint` | TypeScript, ESLint (including architecture boundary rules) | — |
| `pnpm test` | Unit tests: lifecycle state machine (property-based), manuscript validation, dates, slugs | — |
| `pnpm test:emulated` | Security-rules tests and service integration tests (publishing, editions, scheduling, auth, rate limits) | Java; starts the emulators itself |
| `pnpm test:e2e` | Playwright journeys on desktop and mobile against a production build | `pnpm emulators`, `pnpm seed`, `pnpm build` |
| `pnpm check:secrets` | Fails if credentials or `.env` files are tracked | — |

Heavy commands can be wrapped with `scripts/limited.sh <minutes> <command>`, which kills the process tree past a time limit or 4 GB of RSS.

## Repository layout

```
src/domain/         pure business rules: lifecycle, manuscript schema, dates, slugs
src/server/         server-only: Firebase, auth, services, public read model
src/content/        manuscript editor extensions and the JSON→React renderer
src/app/            routes: (house) home/about/archive, memoirs, fiction, studio, api
src/components/     site, publication, reader, studio, editor
tests/              domain, integration (emulators), rules, e2e
scripts/            seed, grant-author, limited.sh, check-secrets
```
