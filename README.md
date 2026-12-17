# ReconAI

<p align="center">
  <img src="screenshots/reconai-logo.svg" alt="ReconAI logo" width="100%">
</p>

<p align="center">
  <strong>AI-Powered Document Reconciliation</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-Apache--2.0-10343D" alt="License: Apache-2.0">
  <img src="https://img.shields.io/badge/Open%20Source-Yes-0A7F3F" alt="Open Source">
  <img src="https://img.shields.io/badge/Powered%20by-Providus%20DocAI-E89B3C" alt="Powered by Providus DocAI">
</p>

<p align="center">
  Open Source • Document Intelligence • Enterprise-Ready
</p>

<p align="center">
  ReconAI is an AI-powered document reconciliation web app: upload procurement documents (purchase orders, receipts, invoices), have them parsed by <strong>Providus's Document Intelligence Layer (DocAI)</strong>, cross-checked by an LLM, and review the results in a findings report with per-file evidence you can click through to the exact line in the source PDF, then send the supplier a follow-up email drafted from the findings.
</p>


<video src="https://github.com/user-attachments/assets/0d5724bd-fab5-41d3-b0fe-79defb4847af" autoplay muted loop playsinline controls width="100%"></video>




<p align="center"><a href="https://providus.ai/case-studies/reconai">Read the case study on the Providus website</a></p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Architecture](#architecture)
- [How we use Providus's Document Intelligence Layer (DocAI)](#how-we-use-providuss-document-intelligence-layer-docai)
- [Reconciliation pipeline](#reconciliation-pipeline)
- [Evidence system](#evidence-system)
- [Security model](#security-model)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Local Storage Notes](#local-storage-notes)
- [Acknowledgements](#acknowledgements)

## Introduction

Procurement reconciliation still runs on spreadsheets and human eyes: a person opens a purchase order, a goods receipt, and an invoice side by side, and manually checks prices, quantities, totals, and math. ReconAI replaces that with one streaming pass.

```
Upload PO / Receipt / Invoice
   -> DocAI parses (text + tables + geometry)
   -> LLM reconciles (one call: report + findings + email drafts)
   -> Report tab: KPIs, findings, evidence viewer, supplier emails
```

## Features

### Upload & parse

PDFs (and images) upload through the app's BFF to Providus DocAI and parse in the background with live progress. Parse state is server-authoritative: a file counts as parsed only when DocAI's parse job actually completed, never from client-side guesswork.

### Files tab

A dense, Drive/Linear-style document table: type icons, date added, status chips (parsed / parsing / not parsed), sortable columns, filename search, per-row + bulk delete with in-app confirmation, and a resizable PDF preview on row click.

<p align="center">
  <img src="screenshots/files-tab.png" alt="Files tab: document table with parse status chips" width="720">
</p>

### Reconciliation

One click runs a multi-way match across a workspace's documents through a reasoning LLM (OpenAI, DeepSeek or Gemini cloud, or a local server), with a live "thinking" stream and stage-by-stage progress while it works. Discrepancies are flagged across **eight finding categories**: overbilling, quantity mismatch, price mismatch, missing items, extra items, unsupported charges, evidence gaps, and calculation errors.

### Findings report

Severity-ranked findings (critical / high / medium / low) with search and column visibility. KPI cards show total billed, total overbilled, and recommended payable — a summary whose money figures are derived from the structured KPI data by the engine. The LLM writes narrative only, never arithmetic.

<p align="center">
  <img src="screenshots/report.png" alt="Report: KPI cards and severity-ranked findings" width="720">
</p>

### Evidence system

Each finding opens an orbital mindmap of its cited files; select up to three to view the source PDFs side by side with **line-level highlights** (the whole table row or text line, not just the matched cell), each citation carrying its own brief reason. Click a citation to jump and pulse.

<p align="center">
  <img src="screenshots/evidence-orbital.png" alt="Evidence orbital: cited files around the finding with line-level highlights" width="720">
</p>

### Supplier follow-up emails

When a reconciliation finds discrepancies, the LLM writes one follow-up email per supplier (in the same response as the report — no second call, no drift). The Report tab shows the drafts read-only with Copy and Open-in-mail-app.

<p align="center">
  <img src="screenshots/supplier-email.png" alt="Supplier follow-up email draft with Copy and Open-in-mail-app" width="720">
</p>

### Workspaces

Knowledge bases as isolated workspaces; reports persist per workspace in the browser (localStorage).

### Bring your own key

No accounts, no signup. Paste a DocAI API key from [platform.providus.ai](https://platform.providus.ai) and the app is yours. The key is sealed into an encrypted, HttpOnly cookie and never returned to the browser. Whatever the key is scoped to — full access, or an RBAC role with specific permissions and resource grants — is exactly what ReconAI can do.

## Architecture

The system is one pipeline: documents in, decisions out.

```
+--------------+   +----------------+   +----------------------+   +--------------+
|  1 . UPLOAD  |-->|  2 . PARSE     |-->|  3 . RECONCILE       |-->|  4 . REVIEW  |
|  Files tab   |   |  Providus      |   |  Engine + LLM        |   |  Report tab  |
|  PDFs/images |   |  DocAI         |   |  one call: report +  |   |  findings .  |
|  -> workspace|   |  -> segments   |   |  findings + email    |   |  evidence .  |
|              |   |    (text,      |   |  drafts              |   |  emails      |
|              |   |    geometry)   |   |                      |   |              |
+--------------+   +----------------+   +----------------------+   +--------------+
        |                   |                      |                        |
        | BFF proxy         | segments feed        | sanitized report       |
        | (API routes,      | BOTH the prompt      | (engine-derived        |
        | auth + path       | and the evidence     | figures)               |
        | allowlist)        | viewer               |                        |
```

Three one-line flows complete the picture:

- **Evidence**: finding → citation → PDF text layer → line-level highlight (DocAI segment row as fallback)
- **Emails**: supplier draft (written in the same LLM response as the report) → Copy / open in mail app
- **Security**: the browser only ever talks to the BFF — no upstream keys reach the client

### Component map

| Layer | Pieces | Responsibility |
|---|---|---|
| **Frontend** | `src/components/dashboard.tsx`, `file-manager.tsx`, `reconcile-runner.tsx`, `report-viewer.tsx` | All screens. No API keys, no direct upstream calls — everything through the BFF. |
| **Evidence viewer** | `src/components/ui/evidence-pdf-viewer.tsx`, `evidence-mindmap.tsx` | Renders cited PDFs in-browser (pdfjs-dist), locates citations in the PDF text layer, draws line-level highlights, orbits cited files. |
| **BFF** | `src/app/api/docai/[...path]/route.ts` | Authenticates the request, validates the requested path against an allowlist, forwards to `{DOCAI_BASE_URL}/v1/...` with the user's DocAI API key as `x-api-key`. |
| **Reconcile API** | `src/app/api/reconcile/route.ts` | SSE stream: calls the LLM provider, forwards reasoning deltas live, returns the sanitized report. |
| **Reconcile engine** | `src/engine/reconcile.ts` | Pure, portable, unit-tested: builds the prompt, calls the LLM, parses + sanitizes the JSON report, derives every figure in code. |
| **Libraries** | `src/lib/evidence-utils.ts`, `pdf-lines.ts`, `kpi-utils.ts`, `file-table.ts`, `session.ts`, `docai-proxy.ts`, `proxy-path-validation.ts`, `format-inline.ts`, `file-status.ts` | Pure logic: citation locating, line grouping, KPI math, file sorting, encrypted sessions, proxying, path allowlists. |
| **Tests** | `src/lib/__tests__/`, `src/engine/__tests__/` | 246 `bun:test` cases — engine, citation location, line grouping, KPI derivation, prompt-injection hardening, email verification. |

## How we use Providus's Document Intelligence Layer (DocAI)

ReconAI is built on top of **Providus's Document Intelligence layer (DocAI)** — the app relays all document/file/parse calls to it through the BFF. Interested in using DocAI for your own documents (parsing, extraction, classification, redaction)? Contact the Providus team at **hello@providus.ai** or **sami@providus.ai**.

DocAI is a hosted service: parsing and file operations consume DocAI credits provisioned by Providus, so running the app end to end requires a Providus account with DocAI credits. Reach out at **hello@providus.ai** to get set up.

The app never talks to DocAI directly. Every document capability goes through the BFF, which authenticates, validates, and relays:

**Auth & workspaces**
- ReconAI has no accounts of its own. The user pastes a **DocAI API key** — minted by an org admin at [platform.providus.ai](https://platform.providus.ai), either full-access or RBAC-scoped. `POST /api/auth/key` validates it with a `GET /v1/knowledge-bases` probe, then seals it into an encrypted JWT cookie (`reconai-session`, HS256, 30 days, HttpOnly) via `jose`. Every relayed request carries it as `x-api-key`; the key is org-scoped by itself, so no org header is sent.
- Because the key *is* the principal, DocAI enforces whatever roles and resource grants its admin attached to it. Key expiry is configured per key in the platform and is not exposed by the API, so an expired or revoked key simply returns 401 and the user pastes a new one.
- Workspaces map to DocAI knowledge bases (`kb_id`); files belong to exactly one KB.

**Files & parsing**
- `GET /files?kb_id=...&include=processing` — the authoritative file list, including parse state. A file counts as parsed when `processing.latest_parse_job.status === 'completed'` (`src/lib/file-status.ts`). No client-side staleness; deleted files simply disappear.
- Uploads (multipart) and deletes relay through the proxy. Parse is triggered server-side; the UI polls status.
- Single-file reads (`GET /files/{id}`, with or without `?include=processing`) wrap the record in a `{ file: ... }` envelope, unlike the list endpoint's flat objects. `unwrapFile` (`src/lib/docai-shapes.ts`) normalizes both shapes so callers stay shape-agnostic.

**Segments — the structured document representation**
- `GET /files/{id}/segments` returns the document as segments: each segment carries `markdown` text plus `coordinates` in a normalized **1000×1000 page space**, and table segments carry `cells` (text, `bbox`, row/col, and a `cellsSource` flag — `projection`, `grid-estimate`, or `table-former`). For `grid-estimate` segments the engine re-estimates column boundaries from text lengths because DocAI's equal-width grid misplaces uneven columns; other sources carry true per-cell geometry and are used as-is.
- Segments feed BOTH halves of the app:
  1. **Reconciliation** — segment text is embedded in the LLM prompt (XML-tagged as untrusted data).
  2. **Evidence viewer** — `locateCitations` matches finding citations to segments/cells, and the segment geometry provides highlight boxes (with a text-layer refinement + full-row expansion on top).

**Why the BFF pattern** — the key is submitted once and then lives only in an HttpOnly cookie the browser cannot read, the path allowlist blocks traversal and out-of-surface endpoints (`/internal/*`, admin, billing, health), and the cookie is validated on every relay.

## Reconciliation pipeline

1. **Prompt construction** (`buildReconciliationPrompt`): document segments are wrapped in `<document>` XML tags and explicitly declared **untrusted data** (prompt-injection hardening: embedded fake instructions/JSON/system-overrides must be ignored; file names are sanitized; the security boundary is restated at the end).
2. **Single LLM call** — the model returns ONE JSON document containing:
   - `documentClassifications` (PO / receipt / invoice / other),
   - `groups` (document sets + KPIs + findings + line items),
   - `unmatchedDocuments`, `summary`, `currency`,
   - `supplierEmails` (per-group vendor contact — verified against the actual document text afterwards),
   - `emailDrafts` (one follow-up email per supplier with findings, written in the same reasoning context as the findings — so the email can never drift from the report).
   - Findings carry strict citations: `"<file>: <location hint>: '<verbatim 5-40 char quote>' [reason: <brief why>]"` — the reason suffix is metadata, never part of the quote.
3. **Provider routing** (`/api/reconcile`, via `src/lib/llm-providers.ts`): `openai/<model>` → OpenAI Responses API (`api.openai.com/v1/responses`, high reasoning effort, no output cap, reasoning summaries streamed), `deepseek/<model>` → DeepSeek API (`api.deepseek.com/v1`, thinking enabled), `gemini/<model>` → Gemini's OpenAI-compatible API, and `lmstudio/<model>` → local OpenAI-compatible server with `reasoning_effort: high`. A missing provider key fails fast with a message naming the variable. Responses stream as SSE; reasoning deltas are forwarded live and matched to plan stages.
4. **Parse + sanitize** (`extractJSON` → `validateReport`): KPIs are clamped via `sanitizeKPIs`, incomplete findings dropped, supplier emails verified against document text (invented addresses replaced by the first real email found via regex, or dropped), email drafts shape-checked (recipient must be a verified supplier email).
5. **Engine-derived figures**: the "Billed − Overbilled = Recommended payable" line is computed in code from the structured KPIs (the LLM never performs this arithmetic — its prose sums used to drift). File ids are stamped onto classifications from the caller's input order.
6. **Template fill**: any supplier with findings but no valid LLM draft gets a deterministic template email, so the email card is never empty.

## Evidence system

- Finding citations are attributed to files (`attributeCitations`) and matched to DocAI segments by `locateCitations` (exact cell text → segment markdown contains → cell contains, with row-hint fallbacks).
- The viewer then re-locates each citation **in the PDF's own text layer** (glyph-exact, digit-equivalence matching) and expands it to the **full visual line**: `src/lib/pdf-lines.ts` groups text-layer items by baseline into lines (tolerance in % of page height) and returns the line's union box + full text. For scanned PDFs with no usable text layer, `segmentRowBox` unions every cell of the row containing the citation (DocAI geometry). Priority: text-layer line → segment row → tight box.
- The citation list shows the full line text plus the citation's `[reason: ...]` — the brief "why this line" written by the LLM.
- The mindmap orbit (three.js) shows all cited files; opening panes renders each PDF with pdfjs-dist and overlays the highlights as positioned boxes.

## Security model

- **BFF-only egress**: the browser submits the key once and never sees it again; every external call is authenticated and path-allowlisted server-side.
- **Prompt injection**: document text is XML-tagged untrusted data with explicit ignore-instructions boundaries; file names sanitized; citation quotes must be verbatim; supplier emails are verified against the document text before use.
- **Credential handling**: the user's API key is sealed in an encrypted JWT cookie (jose, HS256, 30 days), HttpOnly and SameSite=Lax, so client-side JavaScript can never read it. Signing out clears the cookie; the key itself stays valid until revoked at `platform.providus.ai`.
- **Path validation**: `isSafeProxyPath` blocks traversal and out-of-surface DocAI endpoints; the reconcile route requires plain DocAI UUIDs for file ids.

## Tech Stack

- Next.js 16 (App Router, Turbopack), React 19, TypeScript
- Tailwind CSS v4, @base-ui/react (shadcn), lucide-react, framer-motion / motion
- pdfjs-dist (in-browser PDF rendering + text-layer locating)
- three (evidence orbit visualization)
- jose (session cookie encryption)
- bun (package manager / test runner)

## Getting Started

Prerequisites: Node.js 20+ and [bun](https://bun.sh).

```bash
bun install
cp .env.example .env.local   # then set SESSION_SECRET
bun dev
```

Open http://localhost:3000, then paste a DocAI API key when prompted — get one from [platform.providus.ai](https://platform.providus.ai).

### Quick start for users

**What you need**

- A **DocAI API key** from [platform.providus.ai](https://platform.providus.ai), on an account with DocAI credits. Parsing costs 1 credit per page.
- **One** LLM key: `OPENAI_API_KEY`, `DEEPSEEK_API_KEY` or `GEMINI_API_KEY`. You only need the one for the model you will use.
- A `SESSION_SECRET` (any long random string: `openssl rand -base64 32`).

**First run**

1. `bun install`
2. `cp .env.example .env.local`, then fill in `SESSION_SECRET` and your LLM key.
3. `bun dev` and open http://localhost:3000.
4. Paste your DocAI API key.

After editing `.env.local`, stop and restart `bun dev`. Changes are not picked up while it runs.

**Running a reconciliation**

1. Create or pick a workspace.
2. Upload the documents for one purchase: purchase order, delivery note or goods receipt, and invoice. PDFs and images (PNG, JPG, TIFF, WebP, GIF, BMP) are accepted.
3. Wait until every file shows **parsed**.
4. Select at least 2 parsed files and pick a model. The Reconcile button stays disabled until both are done.
5. Click **Reconcile**. A run can take a few minutes; the thinking panel shows progress.
6. Open the **Report** tab for findings, evidence highlights and supplier email drafts.

**Good to know**

- **Pick the model that matches your key.** The picker lists every model whether or not its key is set. Choosing one without a key shows an error naming the missing variable.
- **Reports live only in this browser.** Clearing browser data deletes them, and they do not appear in another browser or on another machine. Copy anything you need to keep.
- **OpenAI organization verification.** OpenAI models stream reasoning summaries, which some OpenAI organizations must verify before use. If a run fails with an error about verification or summaries, verify the organization in the OpenAI dashboard or use a DeepSeek or Gemini model.

### Environment variables (`.env.local`)

| Variable | Purpose |
|----------|---------|
| `SESSION_SECRET` | **Required.** Encrypts the cookie holding the user's API key — generate with `openssl rand -base64 32` |
| `DEEPSEEK_API_KEY` | API key for DeepSeek models used during reconciliation |
| `OPENAI_API_KEY` | API key for OpenAI models used during reconciliation |
| `GEMINI_API_KEY` | API key for Gemini models used during reconciliation |
| `DOCAI_BASE_URL` | Optional. Defaults to `https://api.providus.ai`; on-premises deployments point this at their own instance |
| `LM_STUDIO_URL` | Optional: local OpenAI-compatible LLM server base URL (route `lmstudio/<model>`) |

Set at least one of `OPENAI_API_KEY`, `DEEPSEEK_API_KEY` or `GEMINI_API_KEY`. No DocAI key belongs in `.env` — each user supplies their own in the app.

### Models

The reconcile model selector offers the OpenAI cloud model `openai/gpt-5.6-luna`, DeepSeek cloud models (`deepseek/deepseek-v4-flash`, `deepseek/deepseek-v4-pro`), Gemini cloud models (`gemini/gemini-3.1-flash-lite`, `gemini/gemini-pro-latest`), and any `lmstudio/<model>` served at `LM_STUDIO_URL`. Model routing lives in `src/lib/llm-providers.ts`; the picker list in `src/components/model-selector.tsx`.

## Scripts

```bash
bun dev          # development server
bun run build    # production build
bun run lint     # eslint
bun test         # test suite (bun:test)
```

## Project structure

```
src/
|-- app/
|   |-- api/
|   |   |-- auth/            key (validate + seal) . signout
|   |   |-- docai/[...path]/ whitelisted BFF relay to Providus DocAI
|   |   `-- reconcile/       SSE LLM stream -> report
|   `-- page.tsx             dashboard shell
|-- components/
|   |-- dashboard.tsx        tab shell (Files / Report)
|   |-- file-manager.tsx     Files tab: upload, dense table, preview, delete
|   |-- reconcile-runner.tsx model picker, SSE thinking stream, stages
|   |-- report-viewer.tsx    KPIs, summary, findings, supplier emails
|   `-- ui/                  evidence-pdf-viewer, evidence-mindmap, primitives
|-- engine/
|   `-- reconcile.ts         pure reconciliation engine (prompt, parse, sanitize, derive)
`-- lib/
    |-- docai-proxy.ts       upstream fetch helper (x-api-key)
    |-- evidence-utils.ts    citation locating, attribution, reasons, segmentRowBox
    |-- docai-shapes.ts      unwraps DocAI's { file: ... } response envelope
    |-- llm-providers.ts     LLM provider routing (URLs, keys, request bodies, stream parsing)
    |-- table-text.ts        converts DocAI's HTML tables to plain rows for the prompt
    |-- pdf-lines.ts         text-layer line grouping for line-level highlights
    |-- kpi-utils.ts         KPI sanitization + payable derivation
    |-- file-table.ts        sort/search helpers for the Files table
    |-- session.ts           encrypted JWT cookie holding the API key
    |-- proxy-path-validation.ts  BFF path allowlist
    `-- __tests__/           bun:test suites
```

## Local Storage Notes

### Reconciliation reports — per-workspace

Reports are stored per-workspace under `reconai-last-report-<kbId>` so switching workspaces shows that workspace's report. A legacy global key (`reconai-last-report`) is migrated once on first run after upgrade, then removed.

### Parsed-files tracking — server-side (no localStorage)

Parse status is NOT stored in localStorage. The file list is fetched with `GET /files?kb_id=...&include=processing`, and a file counts as parsed when `processing.latest_parse_job.status === 'completed'` (helper: `src/lib/file-status.ts` → `isFileParsed()`). The old `reconai-parsed-files` localStorage Set was removed — server status is authoritative, works across browsers/devices, and never goes stale (deleted files simply disappear).

Why not per-workspace: parse state belongs to the file (file IDs are globally unique UUIDs owned by exactly one workspace), so a per-workspace key would store identical information twice.

## Acknowledgements

ReconAI was mentored, directed, and reviewed by the Providus team, who also provided access to the Document Intelligence layer (DocAI) that powers it:

- **Sami Haroon** ([@samihk](https://github.com/samihk)) (VP of Engineering) — mentorship and product direction
- **Mujtaba Kamal** ([@mujtabakamal1230](https://github.com/mujtabakamal1230)) (Senior Software Engineer) — engineering review and guidance throughout
