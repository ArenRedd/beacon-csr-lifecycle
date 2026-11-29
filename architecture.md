# Beacon — CSR Lifecycle Bridge · Architecture

> Companion document to the interactive diagram in [architecture.html](architecture.html). Open `architecture.html` in a browser (`xdg-open architecture.html` on Linux, `open architecture.html` on macOS) to step through every flow interactively.

## Overview

Beacon turns scattered WhatsApp updates (`text`, `photo`, `voice`) from CSR field partners into structured, human-verified, hash-chained compliance records and auto-drafts the statutory Companies Act Section 135 **CSR-2** annual report.

## Deployment Modes

| Mode | Toggle Key | Behavior |
| --- | --- | --- |
| **Client Demo** | `demo` | Uses the in-browser React context store (`lib/store.tsx`), seeded portfolio (`lib/seed.ts`), and `WAIT_SOURCE_SIMULATOR` (`lib/parse.ts`). |
| **Production** | `live` | Designed wiring for Twilio WhatsApp webhooks, server-side LLM field extraction, and PostgreSQL persistence for Section 135 records. |

## Components

| ID | Component | Role | Tech / Module |
| --- | --- | --- | --- |
| `partner` | Field Partner | External | WhatsApp Business / `WAIT_SOURCE_SIMULATOR` |
| `operator` | CSR Operator | Operator UI | Browser · React 19 (`http://localhost:3000`) |
| `intake_ui` | Beacon App Shell | App & Lifecycle | Next.js 16 App Router (`lib/store.tsx`, routes `/`, `/intake`, `/audit`, `/csr2`) |
| `parser` | Update Parser | Message Parser | `lib/parse.ts` (confidence-scored field extraction + `needsReview` flags) |
| `lifecycle` | Lifecycle & CSR-2 | App & Lifecycle | `lib/lifecycle.ts` (pace-vs-plan risk) & `lib/crs2.ts` (Sections A–E builder) |
| `chain` | Hash Audit Chain | Chain & Ledger | `lib/chain.ts` (Web Crypto `SHA-256` & linked block sequence) |
| `csr_store` | Project Ledger | Chain & Ledger | `lib/seed.ts` in-memory state (demo) / PostgreSQL (live) |

## Flows

### 1. WhatsApp Field Intake (`/intake`)
1. **Partner → Beacon App Shell:** Field partner sends a receipt photo, voice note, or text update (`consumeUpdate()` / Twilio webhook).
2. **Beacon App Shell → Update Parser:** Runs `parseUpdates()` to extract `amount`, `category`, `milestone`, `payer`, and review flags with confidence scores (`0–1`).
3. **Update Parser → Beacon App Shell:** Returns `ParsedField[]` and marks records with missing documentation or low confidence as `needsReview: true`.
4. **Beacon App Shell → Hash Audit Chain:** Computes a `SHA-256` digest over `block:raw:previousHash` (`lib/chain.ts`) to append an immutable block.
5. **Beacon App Shell → Project Ledger:** Updates project spend utilization and lifecycle activity.

### 2. Human Verification & Audit (`/intake` → `/audit`)
1. **CSR Operator → Beacon App Shell:** Reviewer inspects flagged updates on `/intake` and clicks **Verify**.
2. **Beacon App Shell → Hash Audit Chain:** Calls `verify()` and seals the verifier identity and timestamp into a new chained block.
3. **Hash Audit Chain → Project Ledger:** Transitions the update state to `verified`.
4. **Project Ledger → CSR Operator:** `/audit` renders the full linked block sequence from `genesis` to head.

### 3. Pace vs Plan Risk Detection (`/`)
1. **CSR Operator → Beacon App Shell:** Opens `/` (Lifecycle Dashboard).
2. **Beacon App Shell → Project Ledger:** Reads sanctioned budgets, spend, elapsed timeline `pace`, and `workDone` across 7 stages (`Proposal` → `Closure`).
3. **Project Ledger → Lifecycle & CSR-2:** `riskOf(project)` detects divergence (`on-track`, `at-risk`, `off-track`).
4. **Lifecycle & CSR-2 → CSR Operator:** Renders portfolio KPIs, divergence badges, and stage progress strips.

### 4. Statutory CSR-2 Report (`/csr2`)
1. **CSR Operator → Beacon App Shell:** Navigates to `/csr2`.
2. **Beacon App Shell → Project Ledger:** Aggregates FY `2025–26` sanctioned and verified spent amounts.
3. **Project Ledger → Lifecycle & CSR-2:** `buildCrs2(projects)` generates Sections A–E (Opening Balance, CSR Spent, Unspent/Shortfall, Impact Assessment, Asset Registration).
4. **Lifecycle & CSR-2 → CSR Operator:** Displays and exports the auto-drafted statutory CSR-2 table.
