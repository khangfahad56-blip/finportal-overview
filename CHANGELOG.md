# Changelog

All notable milestones in the development of **FinPortal** from Sprint 0 through `v1.0.0`.
*(Source code commits reside in a private repository; this log tracks user-facing and architectural milestones only.)*

---

## [v1.0.0] — 2026-12-30 (Sprint 5: Exports, Backups, Themes & Launch)

### Added
- **Multi-Format Export Engine:** Filtered CSV (UTF-8 BOM + formula-injection protection preserving pure negative numeric literals), styled multi-sheet Excel (`.xlsx`), and A4 PDF (`.pdf`) exports across Transactions, Home Planning packs, Invoices, Vouchers, and P&L/Tax reports.
- **SHA-256 Workspace Backups:** Tenant-scoped JSON backup exports (excluding passwords, tokens, sessions, and other tenants) and a 2-step dry-run restore workflow requiring exact confirmation phrases and atomic ID remapping.
- **SMTP Email Delivery:** Transactional SMTP email support with API fallback, safe dev console-link fallback, and an owner-only Settings test-email action.
- **Zero-FOUC Dark Mode & 6 Theme Presets:** Cookie-backed SSR light/dark/system mode with Home presets (*Warm Editorial*, *Obsidian & Gold*, *Botanical Sage*) and Business presets (*Executive Navy*, *Graphite Steel*, *Ledger Emerald*).
- **Command Palette & UI Polish:** Global `Ctrl+K` / `Cmd+K` Command Palette, toast notifications, accessible confirmation dialogs, App Router loading skeletons, themed error boundaries, and pure-white print stationery overrides.

### Verified
- Pre-launch tax-math audit confirmed accurate per-label tax aggregation across invoices and posted vouchers.
- Passed strict type-checking, linting (`0` errors, `0` warnings), production build, unauthenticated route/API smoke checks (`23/23`), binary export signature checks, and 1-byte backup tamper rejection.
- Published to Vercel (`sin1`) paired with a clean, non-expiring, schema-only production PostgreSQL branch seeded strictly with baseline RBAC roles.

---

## [v0.4.0] — 2026-12-30 (Sprint 4: Business Accounting Suite)

### Added
- Atomic sequential numbering per `(workspace, document type, year)` for Invoices (`INV`), Receipts (`RCP`), and Vouchers (`PV`, `RV`, `JV`).
- Multi-line invoices with per-line tax percentages, discounts, void-with-reason protection, and append-only receipts preventing overpayment.
- Two-step approval vouchers (`DRAFT` → `APPROVED` → `POSTED` / `VOID`) with overdraft protection and non-cash journal handling.
- Cash-basis Profit & Loss reporting, per-currency receivables aging buckets, tax summaries isolated by `(currency, taxLabel)`, printable A4 document sheets, and a live Operations & Compliance Snapshot on `/business`.

---

## [v0.3.0] — 2026-12-29 to 2026-12-30 (Sprint 3: Home Planning)

### Added
- Household Budgets (`SHARED` / `INDIVIDUAL`) with alert thresholds and customizable periods: `DAILY`, `WEEKLY`, `MONTHLY`, `QUARTERLY`, `YEARLY`, and `CUSTOM` date ranges.
- Recurring Bills with month-end-safe anchor stepping, overdue/due-soon classification, pause/resume controls, and idempotent wallet payment.
- Debts & Loans (`OWED_TO_ME` / `I_OWE`) with optional initial wallet disbursement, repayment history, and overpayment blocking.
- Live **Household Planning Snapshot** on `/home`.

---

## [v0.2.0] — 2026-12-28 to 2026-12-29 (Sprint 2: Multi-Wallets & Core Ledger)

### Added
- Shared & private multi-currency wallets with opening balance materialization and balance-guarded soft-archiving.
- Categories (auto-seeded per portal), `BigInt` minor-unit ledger engine with explicit `IN`/`OUT` directions, deadlock-safe cross-currency transfers, and immutable linked reversals.
- 6-month pure SVG cashflow chart, live dashboard KPIs, comma-friendly decimal parsing (`50,000.00`), and default-blocked overdraft guards with explicit override confirmation.

---

## [v0.1.0] — 2026-12-27 (Sprint 1: Workspaces, Hybrid RBAC & Audit Log)

### Added
- Multi-tenant workspace creation, active portal switching, and SHA-256 hashed email invitations.
- Hybrid RBAC engine backing 36 permissions, 8 global system roles, and custom workspace roles with privilege-escalation and last-owner lockout guards.
- Append-only, secret-redacting audit log viewer and distinct `/home` and `/business` portal shells with permission-gated navigation.

---

## [v0.0.0] — 2026-12-27 (Sprint 0: Foundation & Auth)

### Added
- Next.js 16 (App Router, Turbopack), TypeScript strict, Tailwind CSS v4, and Prisma 7 PostgreSQL schema baseline.
- Better Auth email/password flows with email verification, password reset (revoking active sessions), route guard proxy, and Liquid Glass auth screens.
- 8-point grid design rules, above-the-fold laptop-first layout, and paired `Bricolage Grotesque` + `Figtree` typography (`tabular-nums`).
- Idempotent seed baseline (36 permissions, 8 system roles, 137 mappings; zero demo data).
