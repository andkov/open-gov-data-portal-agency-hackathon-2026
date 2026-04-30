# Contributor Onboarding — Open Gov Data Portal Hackathon 2026

> **Audience**: Authors already familiar with [`govalta/quick-start-template`](https://github.com/GovAlta/quick-start-template) and [`andkov/caseload-forecast-demo`](https://github.com/andkov/caseload-forecast-demo) who want to understand and contribute to this repository.

This document maps the concepts, tools, and workflows you already know (R, RStudio / VS Code, `flow.R`, Quarto, Ferry–Ellis pipeline, AI persona system) onto the patterns used in this TypeScript / Next.js web application.

---

## 1. The Big Picture

| What you know | What this repo does |
|:---|:---|
| Open-data pipeline producing static HTML reports | Open-data platform delivering **live** challenge pages + conversational AI search |
| Local R scripts (`flow.R`) | TypeScript Node scripts (`scripts/ingest-api.ts`, `scripts/optimize-db.ts`) |
| SQLite / Parquet intermediate storage | Azure PostgreSQL 16 with `pgvector` and 38 materialized views |
| ARIMA forecasting + Quarto HTML output | Next.js pages served from pre-computed MV results + real-time `/api/ask` GPT SQL |
| `config.yml` parameters | `.env.local` environment variables |
| RStudio / Positron with `llms.txt` | VS Code with `.github/copilot-instructions.md` and GitHub Copilot |
| AI persona system (`ai/personas/`) | GitHub Copilot Agents (`.github/agents/`) |

The repo contains **two distinct surfaces** that share the same database:

1. **Web app** (`app/`, `components/`, `lib/`) — a Next.js 16 site users open in a browser.
2. **MCP server** (`src/`) — a Model Context Protocol stdio server for Claude Desktop that exposes the same data through 22 tools + 10 prompt templates.

---

## 2. Repository Layout Decoded

```
app/                     ← Next.js routes (like analysis/ in R repos)
  challenges/            ← one sub-folder per challenge (pages 1–10)
  ask/                   ← conversational "ask the data" (like EDA + report)
  access/                ← login gate (middleware.ts controls access)
  api/                   ← server-side API handlers (ask, translate, share, tts…)
  entity/[name]/         ← entity profile pages (cross-ref contracts/grants/T3010)
components/              ← shared UI (charts, navigation, AutoTranslate…)
lib/                     ← shared logic (db.ts, i18n, chart selection, ask-stream)
scripts/                 ← ETL + schema setup (analogous to manipulation/ in R)
  ingest-api.ts          ← Ferry equivalent: stream CKAN datasets into Postgres
  optimize-db.ts         ← Ellis/Mint equivalent: create 38 materialized views
  generate-embeddings.ts ← pgvector embeddings for fuzzy entity matching
src/                     ← MCP server (Claude Desktop integration)
tests/audit/             ← Playwright tests (like Quarto validation chunks)
middleware.ts            ← access-code cookie gate
.env.example             ← template for secrets (like config.yml but for creds)
```

---

## 3. Language & Toolchain Quick-Reference

| R world | TypeScript / Node world |
|:---|:---|
| `Rscript flow.R` | `npm run dev` / `npm run build` |
| `install.packages(...)` | `npm install` |
| `config.yml` runtime params | `.env.local` environment vars |
| `library(tidyverse)` | `import { ... } from "..."` |
| `dplyr::filter()` | `array.filter()` or SQL via `lib/db.ts` |
| `ggplot2` | `recharts` (React charting library) |
| `quarto render` | `npm run build` → Next.js static + server output |
| `.lintr` | TypeScript compiler (`tsc --noEmit`) |
| `devtools::test()` | `npm test` / `npx playwright test` |

### TypeScript in 60 seconds for R programmers

```typescript
// R:   x <- list(name = "Alice", age = 30)
// TS:
const x = { name: "Alice", age: 30 };          // object literal

// R:   f <- function(a, b) a + b
// TS:
const f = (a: number, b: number): number => a + b;   // arrow function

// R:   df %>% filter(score > 0.5) %>% pull(id)
// TS (SQL via lib/db.ts):
const rows = await query("SELECT id FROM mv WHERE score > 0.5");

// R:   map_dfr(urls, ~read_csv(.x))
// TS:
const results = await Promise.all(urls.map(url => fetch(url).then(r => r.json())));
```

---

## 4. Pipeline Analogy — Ferry / Ellis → scripts/

In your R workflow the pipeline is:

```
Ferry (import raw) → Ellis (clean) → Mint (model-ready) → Train → Forecast → Report
```

In this repo the equivalent three-step bootstrap is:

```
ingest-api.ts (Ferry)  →  optimize-db.ts (Ellis/Mint)  →  generate-embeddings.ts (optional)
       ↓                          ↓
  raw tables in Postgres      38 materialized views (MVs)
```

After bootstrapping, the "report" is always live: Next.js pages read from MVs on every request.

### Key data tables

| Table | Analogy | Description |
|:---|:---|:---|
| `contracts` | raw ferry output | Federal proactive disclosure contracts (1.26M rows) |
| `grants` | raw ferry output | Grants & contributions (1.28M rows) |
| `t3010_*` | raw ferry output | CRA charity returns — 6 sub-tables (1.22M rows) |
| `adverse_media_matches` | derived ferry | Sanctions, wrongdoing, filing lapses |
| `mv_*` | Ellis/Mint output | 38 pre-computed materialized views — **single source of truth for all pages** |
| `entity_embeddings` | derived | pgvector embeddings for fuzzy BN / name matching |

**Never re-derive a metric on a page.** If the number should exist, it belongs in an MV in `scripts/optimize-db.ts`.

### Schema gotchas (permanent, document-them-once)

- BN column inconsistency: `grants.recipient_business_number` (long) vs. `adverse_media_matches.bn` and all `mv_*` tables (9-digit short form). Always join on `substr(bn, 1, 9)`.
- `t3010_transfers` uses `donor_bn` / `donee_bn`.
- `contracts` has **no BN column**.
- CRA T3010 columns `gov_funding_provincial` (L4130 = investment income) and `gov_funding_other` (L4140 = other revenue) are **not** government funding — only `gov_funding_federal` (L4120) is.

---

## 5. The Web App — Next.js Concepts for R Developers

Next.js 16 uses the **App Router** pattern. Think of each folder in `app/` as a separate Quarto document that renders on the server.

```
app/
  challenges/
    1/page.tsx     ← Zombie Recipients page (server component, queries DB)
    2/page.tsx     ← Ghost Capacity page
    …
  ask/
    page.tsx       ← Conversational Ask-the-Data UI
  api/
    ask/route.ts   ← POST handler: user text → GPT SQL → DB → streaming response
```

### Server vs. Client components

| Type | When | Analogy |
|:---|:---|:---|
| **Server component** (default) | Queries DB, no browser events | A Quarto chunk that runs at render time |
| **Client component** (`"use client"`) | User interaction (sorting, toggling) | A Shiny widget |

Challenge pages are server components — they query a materialized view and render a static table + chart. The `/ask` page is mostly client-side because it streams SSE tokens and manages conversation state.

### Adding or modifying a challenge page

1. Find the relevant MV in `scripts/optimize-db.ts` (or add one).
2. Query it in `app/challenges/N/page.tsx` using `lib/db.ts`:

```typescript
import { query } from "@/lib/db";

export const dynamic = "force-dynamic";  // always include — disables ISR cache

export default async function ChallengePage() {
  const rows = await query("SELECT * FROM mv_zombie_recipients LIMIT 50");
  return <YourComponent data={rows} />;
}
```

3. Add a chart using an existing chart component in `components/charts/` or a Recharts primitive.

---

## 6. AI Features — Where Your Existing Intuition Applies

### 6.1 `/api/ask` — natural-language → SQL → live results

This is the closest equivalent to your R EDA workflow, but instead of writing `dplyr` or SQL yourself, **GPT-4.1 writes the SQL** in response to a plain-English question. The self-healing loop in `lib/ask-stream.ts` refeeds schema to the model when generated SQL fails — a pattern analogous to iterative data exploration in R.

**Key files:**

| File | Role |
|:---|:---|
| `app/api/ask/route.ts` | POST endpoint, orchestrates the conversation |
| `lib/ask-stream.ts` | SSE streaming helper + retry / schema-injection loop |
| `app/ask/page.tsx` | Chat UI — renders cards, charts, follow-up suggestions |

### 6.2 MCP server (`src/`) — Claude Desktop integration

The `src/index.ts` file exports an MCP server your users can plug into Claude Desktop. It gives Claude 22 tools to query the same PostgreSQL database. Think of it as a programmatic API to the same data that the web app visualises. If you have Claude Desktop installed, you can add this server and interrogate the portal data through natural-language conversation.

**Configuration** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "opengovdataportal": {
      "command": "node",
      "args": ["/path/to/repo/dist/index.js"],
      "env": { "DATABASE_URL": "postgresql://..." }
    }
  }
}
```

### 6.3 GitHub Copilot agent modes

This repo ships two custom Copilot agents in `.github/agents/`:

| Agent | When to use |
|:---|:---|
| `data-analyst-expert` | "Analyze this data / find patterns / identify trends" |
| `ui-accessibility-designer` | "Review this design for accessibility / check WCAG compliance" |

Activate them in VS Code Copilot Chat with `@data-analyst-expert` or `@ui-accessibility-designer`.

A standing Copilot instructions file (`.github/copilot-instructions.md`) loads project context automatically for every Copilot Chat session — equivalent to loading the active persona + mission + method files in your R repos.

---

## 7. Development Workflow

### 7.1 First-time setup

```bash
# 1. Clone and install
git clone https://github.com/andkov/open-gov-data-portal-agency-hackathon-2026.git
cd open-gov-data-portal-agency-hackathon-2026
npm install

# 2. Configure environment
cp .env.example .env.local
# Edit .env.local — you need:
#   DATABASE_URL  (Azure PostgreSQL or local Postgres 16 + pgvector)
#   ACCESS_CODE   (any string — used as an access gate cookie)
#   AZURE_OPENAI_ENDPOINT + AZURE_OPENAI_DEPLOYMENT  (for /ask)

# 3. (If you have a fresh DB) Load data — takes 1–2 hours
npx tsx scripts/ingest-api.ts          # Ferry: stream CKAN data into Postgres
npx tsx scripts/optimize-db.ts         # Ellis/Mint: create 38 materialized views
npx tsx scripts/generate-embeddings.ts # Optional: pgvector fuzzy matching

# 4. Start the app
npm run dev   # http://localhost:3000/?code=YOUR_ACCESS_CODE
```

### 7.2 Day-to-day development loop

```bash
npm run dev                     # live reload, App Router HMR
npx tsc --noEmit                # type-check (replaces R's lintr)
npm run build                   # full build — run before PRs
```

### 7.3 Running tests

```bash
# Unit / integration tests (MCP server source)
npm test

# Playwright audit suite (requires a running app)
BASE_URL=http://localhost:3000 ACCESS_CODE=your_code npx playwright test tests/audit/
```

### 7.4 Running the MCP server locally

```bash
npm run build:mcp               # compiles src/ → dist/
npm run dev:mcp                 # run stdio server with tsx (no compile step)
```

---

## 8. Contribution Rules

| Rule | Detail |
|:---|:---|
| **No direct pushes to `main`** | All changes via pull request |
| **CI must pass** | CodeQL (security), type-check (`tsc --noEmit`), build |
| **Code-owner review required** | `@JCrossman` must approve every PR (see `CODEOWNERS`) |
| **PR template** | Fill in the summary, verification checklist, and screenshots |
| **No committed secrets** | All credentials in `.env.local` (gitignored) |
| **MV is truth** | Never compute a metric on a page that belongs in a materialized view |

### PR checklist (from `.github/pull_request_template.md`)

- [ ] `npm run build` passes locally
- [ ] `npx tsc --noEmit` is clean
- [ ] If touching SQL/MVs: spot-checked at least 3 entities against live data
- [ ] No secrets, internal docs, or hard-coded credentials introduced

### Security issues

Follow [`SECURITY.md`](../SECURITY.md) — do **not** open a public issue for vulnerabilities.

---

## 9. AI Tooling Cheat-Sheet

### `.github/copilot-instructions.md`

Contains the standing instructions GitHub Copilot reads for every chat in this repo. Equivalent to `ai/project/mission.md` + `ai/project/method.md` + active persona loaded into `.github/copilot-instructions.md` in your R repos.

### `llms.txt`

A brief machine-readable overview of the repo, analogous to its role in Positron-based R projects.

### `.copilot-persona`

Names the default AI persona for this repo (`developer`). You can override it in Copilot Chat by asking Copilot to "act as a data analyst" or by using one of the built-in agents (`@data-analyst-expert`).

### Recommended Copilot prompt patterns for this repo

```
# Understand a challenge
"Explain how the Zombie Recipients challenge (Challenge 1) works,
 tracing from the materialized view in optimize-db.ts to the page component."

# Add a new finding to a challenge page
"Add a bar chart to app/challenges/4/page.tsx showing the top 10 contracts
 by amendment ratio. Use the mv_sole_source MV and the BarChartComponent
 pattern from challenges/5."

# Debug a failing SQL query
"The query in app/api/ask/route.ts failed with 'column does not exist'.
 Use the information_schema self-healing pattern already in lib/ask-stream.ts."

# Understand bilingual support
"How does AutoTranslate work? Trace a server-rendered string from
 components/AutoTranslate.tsx through /api/translate to the user."
```

---

## 10. Concepts Map — Glossary for Cross-Repo Orientation

| This repo's term | Quick-start-template equivalent | Meaning |
|:---|:---|:---|
| Materialized view (`mv_*`) | CACHE project schema | Pre-computed, analysis-ready table (source of truth) |
| `scripts/ingest-api.ts` | `1-ferry.R` | Import raw CKAN data into staging storage |
| `scripts/optimize-db.ts` | `2-ellis.R` + `3-mint-IS.R` | Transform raw → clean → analysis-ready views |
| `app/challenges/N/page.tsx` | `analysis/report-1/report-1.qmd` | Final output for one analytical question |
| `app/api/ask/route.ts` | `4-train.R` + `5-forecast.R` (interactive) | Generates and executes analytical queries on demand |
| `lib/db.ts` | `scripts/R/functions.R` | Shared database client / utility layer |
| `components/charts/` | `scripts/graphing-utilities.R` | Reusable visualisation primitives |
| `.env.local` | `config.yml` (secrets part) | Runtime configuration — never committed |
| `CODEOWNERS` | (manual review gate) | Who must approve PRs |
| `.github/workflows/codeql.yml` | `.github/workflows/` | Automated CI — security scan on every PR |
| `@data-analyst-expert` agent | `project-manager` / `research-scientist` persona | Specialised AI assistant activated in Copilot Chat |

---

## 11. Skill-Building Path

If you are comfortable with the R pipeline repos and want to contribute meaningfully to this repo, work through these steps in order:

1. **Read `README.md` end-to-end** — understand the 10 challenges and the architecture diagram.
2. **Get the app running locally** (Section 7.1 above). Use a pre-seeded Postgres dump if available.
3. **Browse a challenge page** in the browser, then open the corresponding `app/challenges/N/page.tsx` and trace its `query()` call to the MV in `optimize-db.ts`.
4. **Make a trivial UI change** — change a label or a colour in a component, confirm the type-check passes and the build succeeds.
5. **Read `lib/ask-stream.ts`** — understand how the GPT-4.1 SQL loop works and how it self-heals on schema errors.
6. **Read `src/index.ts`** (first 150 lines) — understand how the MCP tools map to the same query layer.
7. **Write a new materialized view** in `optimize-db.ts`, query it from a new or existing challenge page, and open a PR.
8. **Try the MCP server** with Claude Desktop — ask it questions that mirror the 10 challenges.

---

*Licensed MIT. Data governed by the [Open Government Licence — Canada](https://open.canada.ca/en/open-government-licence-canada).*
