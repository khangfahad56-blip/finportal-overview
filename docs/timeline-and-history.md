# Timeline & Project History

This narrative documents how **FinPortal** progressed from initial architecture blueprints to a live `v1.0.0` dual-portal deployment in December 2026.

---

## Chronological Journey

### Planning & Blueprint Lock (December 27, 2026)
Before generating application code, six core blueprints were written and locked: business requirements, product requirements, UI/UX design system specification, sprint roadmap, system architecture, and a living status/timeline log. Defining workspace isolation, permission keys, and `BigInt` decimal rules up front prevented costly structural rewrites in later sprints.

### Sprint 0 (`v0`) — Foundation, Schema & Liquid Glass Auth (December 27, 2026)
- Scaffolded the Next.js 16 (App Router, Turbopack), React 19, TypeScript strict, and Tailwind CSS v4 foundation with security headers and a single-click Windows local launcher.
- Designed the full dual-portal Prisma 7 PostgreSQL schema covering identity, workspaces, hybrid RBAC, wallets, multi-currency ledger entries, planning tables, SMB accounting tables, and append-only audit logs.
- Integrated Better Auth with email verification, password reset (revoking active sessions), safe local dev email fallback, and server-guarded route protection.
- Established the **8-point grid**, laptop-first above-the-fold layout discipline, and paired **Bricolage Grotesque** (display / Home) with **Figtree** (UI, tables, Business, `tabular-nums`), moving explicitly away from generic template fonts.
- Idempotently seeded **36 permissions**, **8 global system roles**, and **137 role-permission mappings** with zero demo user data.

### Sprint 1 (`v1`) — Workspaces, Hybrid RBAC & Audit Log (December 27, 2026)
- Built the server-only RBAC engine, active workspace switcher, CSRF origin check, SHA-256 hashed workspace invites, and secret-redacting append-only audit logger.
- Implemented full CRUD APIs for workspaces, members, invites, custom roles (with privilege-escalation guards and last-owner lockout protection), and read-only filtered audit logs.
- Built visually distinct `/home` and `/business` portal shells, permission-gated navigation, `<AccessDenied />` server boundaries, and interactive management screens verified via automated HTTP smoke tests.

### Sprint 2 (`v2`) — Multi-Wallets & Exact `BigInt` Ledger Engine (December 28–29, 2026)
- Upgraded TLS connection defaults for future driver compatibility and added explicit `IN` / `OUT` transaction direction rules to eliminate ambiguous signed-amount bugs.
- Built the atomic `BigInt` ledger engine handling wallet creation with opening balances, standard entries, deadlock-safe cross-currency transfers, paired transfer reversals, and `PRIVATE` wallet filtering.
- Delivered wallets, categories, transactions, live 6-month SVG cashflow charts, and live overview dashboards in both portals.
- **Polish Pass (`S2-P1`–`S2-P4`):** Added comma-friendly decimal parsing (`50,000.00`), default-blocked wallet overdraft checks with explicit override consent, cross-currency transfer UX fixes, subtle custom scrollbars, and refined Home KPI harmony.

### Sprint 3 (`v3`) — Home Budgets, Recurring Bills & Debts/Loans (December 29–30, 2026)
- Added atomic planning engines for household budgets, month-end-safe recurring bill scheduling (with overdue/due-soon classification and idempotent payments), and debts/loans tracking (with optional wallet disbursements and overpayment guards).
- Built interactive planning managers, repayment history modals, and the live **Household Planning Snapshot** on `/home`.
- **Polish Pass (`S3-P1`–`S3-P3`):** Expanded budgets from monthly-only to full **customizable date periods** (`DAILY`, `WEEKLY`, `MONTHLY`, `QUARTERLY`, `YEARLY`, and `CUSTOM` date ranges).

### Sprint 4 (`v4`) — Business Accounting Suite (December 30, 2026)
- Added atomic sequential document numbering (`INV`, `RCP`, `PV`, `RV`, `JV`), multi-line invoices with per-line tax percentages and discounts, append-only payment receipts, and 2-step voucher approval workflows (`DRAFT` → `APPROVED` → `POSTED` / `VOID`).
- Built cash-basis Profit & Loss reporting, per-currency receivables aging buckets, and tax summaries isolated strictly per `(currency, taxLabel)`.
- Delivered flat architectural Business managers, printable A4 document sheets with signature blocks, and the live **Operations & Compliance Snapshot** on `/business`.

### Sprint 5 (`v5` / `v1.0.0`) — Exports, Backups, Themes & Launch (December 30, 2026)
- Completed a pre-launch **tax-math verification audit** confirming invoice output tax calculations matched stored documents to the exact minor unit.
- Added **CSV**, **XLSX**, and **PDF** export engines with formula-injection neutralization and hardened download headers across transactions, planning packs, invoices, vouchers, and P&L/tax reports.
- Added **SHA-256 tamper-checked JSON workspace backups**, 2-step dry-run restore verification, and **SMTP transactional email delivery** with a live test button in Settings.
- Shipped **zero-FOUC Dark Mode**, **6 handcrafted theme presets**, a keyboard **`Ctrl+K` Command Palette**, toast notifications, accessible confirmation dialogs, App Router loading skeletons & error boundaries, and pure-white print stationery overrides.
- Ran final security, lint (`0` errors, `0` warnings), type-check, production build, HTTP smoke (`23/23`), and binary export/backup tamper tests, tagged **`v1.0.0`**, and deployed to Vercel (`sin1`) paired with a clean schema-only production PostgreSQL branch.

---

## Key Decisions & Real-World Pivots

| Decision / Pivot | Why It Happened | Outcome |
| :--- | :--- | :--- |
| **Flexible Budget Periods (`S3-P1`)** | Early manual testing showed families track weekly groceries, annual insurance, and fixed travel dates—not just calendar months. | Expanded budgets additively to support `DAILY`, `WEEKLY`, `MONTHLY`, `QUARTERLY`, `YEARLY`, and `CUSTOM` date windows without breaking existing rows. |
| **Default Overdraft Protection (`S2-P1`)** | Real-world ledger testing revealed accidental typos could silently push wallet balances negative. | Enforced exact `BigInt` balance checks blocking negative projections by default unless the user explicitly checks an override confirmation. |
| **Cash-Basis P&L Reporting (`S4-1`)** | Counting both issued invoices and received payments as revenue creates classic double-counting bugs. | Restricted P&L totals strictly to `POSTED` cash ledger movements, while tracking unpaid invoices separately in per-currency Receivables Aging. |
| **Pre-Launch Tax-Total Audit (`S5-1`)** | A test summary showed a higher-than-expected tax total when reviewing a sample store (`Demo Business`) holding multiple test records. | Audited the engine directly against database records: confirmed zero math bug (two separate paid `GST` invoices summed accurately, while `GST` and `WST` voucher taxes stayed cleanly isolated). |
| **Calm Unified KPI Cards (`S5-8`)** | Four competing pastel card backgrounds on `/home` felt noisy compared to the calm editorial vision. | Replaced mismatched fills with a unified serene KPI surface + subtle semantic dot indicators, paired with 6 selectable presets (preserving the bold charcoal-and-gold option inside *Obsidian & Gold*). |
| **Pure-White Print Override (`S5-9C`)** | Dark Mode made printed invoices and browser print previews unusable if paper backgrounds inherited dark theme colors. | Locked document preview sheets and `@media print` rules to crisp `#FFFFFF` paper and `#0F172A` ink regardless of the active UI theme. |
| **Private Source, Public Showcase** | Wanted to protect proprietary application logic and operational details while still sharing architecture, history, and engineering lessons openly. | Published this clean Markdown-only overview repository completely isolated from the private source repository. |
