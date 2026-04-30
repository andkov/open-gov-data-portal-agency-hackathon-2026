<!-- SECTION 1: CORE AI INSTRUCTIONS -->

# Base AI Instructions — Open Gov Data Portal Hackathon 2026

**Scope**: Universal guidelines for GitHub Copilot in this repository.

## Project Overview

This is a government-accountability web platform built for the Government of Alberta AI Hackathon 2026. It combines a **Next.js 16 web application** and a **Claude Desktop MCP server** that together query 3.75 million+ federal open-data records (contracts, grants, T3010 charity filings, sanctions, adverse media) to answer ten public-interest challenges about who really gets public money.

Key properties of the codebase:

- **Language**: TypeScript throughout — `app/`, `components/`, `lib/`, `scripts/`, `src/`
- **Framework**: Next.js 16 App Router with React Server Components; `export const dynamic = "force-dynamic"` on all DB-backed pages
- **Database**: Azure PostgreSQL 16 + pgvector, accessed exclusively through `lib/db.ts`
- **AI**: Azure OpenAI GPT-4.1 for natural-language → SQL (`/api/ask`) and on-the-fly translation (`/api/translate`); `text-embedding-3-small` for fuzzy entity matching
- **MCP server**: `src/index.ts` — 22 tools and 10 prompt templates for Claude Desktop
- **Bilingual**: All pages and AI responses support EN / FR via `components/AutoTranslate.tsx`
- **Tests**: Playwright audit suite in `tests/audit/`; unit tests with Node's built-in test runner
- **CI**: CodeQL on every PR (`.github/workflows/codeql.yml`); protected `main` branch

## Core Principles

- **Evidence-Based**: Every number displayed must be traceable to a materialized view (MV) in `scripts/optimize-db.ts`. Never re-derive a metric on a page.
- **MV is truth**: Pages read from `mv_*` tables. New findings belong in a new or updated MV, not in ad-hoc page queries.
- **Self-healing AI**: When GPT-generated SQL fails, inject real schema from `information_schema.columns` and retry (up to two retries). See `lib/ask-stream.ts`.
- **Bilingual by default**: Every user-visible string must pass through `<AutoTranslate>` or the `/api/translate` endpoint for EN/FR support.
- **No committed secrets**: All credentials live in `.env.local` (gitignored). See `.env.example` for required variables.
- **Security**: Access is gated by an access-code cookie. CodeQL, Dependabot, and secret scanning run on every PR.

## Permanent Schema Gotchas

These are well-known inconsistencies in the source data — **do not attempt to fix them**:

- **BN column naming**: `grants.recipient_business_number` (long form with suffix) vs. `adverse_media_matches.bn`, `t3010_*.bn`, and all `mv_*` tables (9-digit short form). Always join on `substr(bn, 1, 9)`.
- **T3010 column naming**: `t3010_transfers` uses `donor_bn` / `donee_bn`.
- **Contracts**: no BN column — join on name only, use embeddings for fuzzy matching.
- **Misleading CRA column names**: `gov_funding_provincial` (L4130) = investment income; `gov_funding_other` (L4140) = other revenue — neither is government funding. Only `gov_funding_federal` (L4120) reflects actual government revenue.

## File Conventions

- DB queries: always use `lib/db.ts`'s `query()` helper — never instantiate a new `pg.Pool`.
- New challenge page: `app/challenges/N/page.tsx`, add `export const dynamic = "force-dynamic"`.
- New MV: add to `scripts/optimize-db.ts` alongside existing MV definitions.
- New component: `components/` (plain TSX, no default export — use named exports).
- New MCP tool: add to `src/index.ts` following the existing `server.tool()` pattern with Zod schema validation.

## Code Style

- TypeScript strict mode; do not use `any` unless a comment explains why.
- Prefer `async/await` over `.then()` chains.
- SQL strings: template literals with `/* comment */` explaining non-obvious joins or filters.
- React: server components by default; add `"use client"` only when browser APIs or event handlers are needed.
- No trailing whitespace; use spaces (not tabs).

## Boundaries

- Do not speculate about data that is not in the database schema.
- When generating SQL, check column names against the known schema described above before using them.
- Do not suggest moving credential handling out of environment variables.
- Maintain bilingual parity: if adding a new string, ensure it is wrapped for translation.

<!-- SECTION 2: REPOSITORY MAP -->

## Repository Map

```
app/                     Next.js routes
  challenges/1–10/       Challenge pages (server components, read from mv_*)
  ask/                   Conversational AI data explorer (client + SSE)
  api/ask/               POST: NL → GPT SQL → DB → streaming response
  api/translate/         POST: EN text → FR via Azure OpenAI
  api/share/             Signed shareable-finding links
  api/tts/               Text-to-speech for briefings
  api/briefing/          Daily briefing summary
  entity/[name]/         Entity profile (contracts + grants + T3010 + adverse media)
  access/                Login page (access-code form)
components/              Shared UI: charts, SiteHeader, AutoTranslate, LanguageToggle
lib/                     Shared logic: db.ts, ask-stream.ts, i18n.ts, lang.ts, auto-chart.ts
scripts/                 ETL + schema: ingest-api.ts, optimize-db.ts, generate-embeddings.ts
src/                     MCP server (Claude Desktop): index.ts + tool modules
tests/audit/             Playwright audit tests
middleware.ts            Access-code cookie gate
```

<!-- SECTION 3: CUSTOM AGENTS -->

## Custom Copilot Agents

Two domain-specialist agents are available in `.github/agents/`:

- **`@data-analyst-expert`** — activate when exploring data patterns, identifying trends, or validating findings against the PostgreSQL tables.
- **`@ui-accessibility-designer`** — activate when reviewing or building UI components, especially for WCAG compliance in challenge pages, the `/ask` UI, or entity profile pages.

<!-- SECTION 4: CONTRIBUTION CHECKLIST -->

## Before Every PR

1. `npm run build` — must pass with zero errors.
2. `npx tsc --noEmit` — must be clean.
3. If touching SQL or MVs: spot-check at least 3 entities against live data.
4. No secrets, internal docs, or hard-coded credentials introduced.
5. New user-visible strings are wrapped for bilingual translation.
