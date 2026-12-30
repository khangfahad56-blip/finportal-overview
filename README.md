# FinPortal v1.0.0

**Dual-Portal Home & Business Financial Ledger**

![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0-1E3A5F?style=flat-square)
![Next.js 16](https://img.shields.io/badge/Next.js-16-0F172A?style=flat-square)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2D3748?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Serverless-336791?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square)
![Source Private](https://img.shields.io/badge/Source-Private-475569?style=flat-square)
![Docs Public](https://img.shields.io/badge/Docs-Public-0F6A52?style=flat-square)

**Live Demo:** [https://finportal.vercel.app](https://finportal.vercel.app)

---

**Quick Links:** [Live Demo](https://finportal.vercel.app) · [Product Gallery](#product-gallery) · [Architecture](docs/architecture.md) · [Timeline & History](docs/timeline-and-history.md) · [Development Process Guide](docs/development-process.md) · [Tester Checklist](docs/testing-guide.md) · [Changelog](CHANGELOG.md) · [Notice](NOTICE.md)

[![FinPortal v1.0.0 — Dual-Portal Home & Business Financial Ledger](assets/finportal-showcase.jpg)](https://finportal.vercel.app)

---

## Overview

Simple expense trackers break down when a small business needs invoices, tax separation, and approval trails. Full ERP suites overwhelm families trying to split household bills, track personal loans, and manage monthly budgets.

**FinPortal** solves both under a single verified account by separating everyday household planning and small-business accounting into two isolated portals backed by one exact decimal ledger:

- **Home Portal (`/home`)** — Built for households and personal finance. Features customizable budgets, recurring bills with month-end-safe scheduling, debts & loans with repayment tracking, and family roles (`Head of Household`, `Spouse`, `Parent`, `Grandparent`, `Child`) with private wallet protection.
- **Business Portal (`/business`)** — Built for small-business operators and accountants. Features collision-safe sequential invoicing (`INV`), append-only receipts (`RCP`), two-step approval vouchers (`PV`, `RV`, `JV`), cash-basis Profit & Loss reporting, per-currency receivables aging, and tax-label-separated summaries for business roles (`Owner`, `Accountant`, `Staff`).

> *Source code is intentionally kept private. This public repository serves as the living project showcase, technical overview, and engineering process guide.*

---

## Product Gallery

Click any screen to view the full-resolution studio frame.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/landing-hero.jpg">
        <img src="assets/landing-hero.jpg" alt="FinPortal v1.0.0 Landing Experience" width="100%" />
      </a>
      <br />
      <strong>Landing Experience (<code>/</code>)</strong><br />
      <sub>Laptop-first above-the-fold entry featuring <em>Bricolage Grotesque</em> display typography, <em>Figtree</em> UI copy, and the shared dual-portal foundation pillars.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="assets/home-portal.jpg">
        <img src="assets/home-portal.jpg" alt="FinPortal Home Portal — Obsidian and Gold" width="100%" />
      </a>
      <br />
      <strong>Home Portal — Obsidian &amp; Gold (<code>/home</code>)</strong><br />
      <sub>Household overview with warm charcoal-and-gold accents, unified KPI surfaces, <code>Ctrl+K</code> Command Palette, and dedicated Budgets, Recurring Bills, and Debts &amp; Loans modules.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/business-portal.jpg">
        <img src="assets/business-portal.jpg" alt="FinPortal Business Portal — Executive Dark" width="100%" />
      </a>
      <br />
      <strong>Business Portal — Executive Dark (<code>/business</code>)</strong><br />
      <sub>Architectural workspace for SMB owners and accountants with sequential Invoices, Receipts, 2-step approval Vouchers, P&amp;L &amp; Tax reporting, Team &amp; Invites, and Audit Log.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="assets/business-wallets.jpg">
        <img src="assets/business-wallets.jpg" alt="FinPortal Multi-Currency Wallets" width="100%" />
      </a>
      <br />
      <strong>Multi-Currency Wallets (<code>/business/wallets</code>)</strong><br />
      <sub>Exact <code>BigInt</code> balances grouped strictly per currency (never mixing different currencies) with shared/private visibility controls and manual or API-ready sync tags.</sub>
    </td>
  </tr>
</table>

---

## Core Highlights

| Capability | What It Does |
| :--- | :--- |
| **Exact `BigInt` Money Math** | All amounts use fixed-precision minor-unit `BigInt` arithmetic (`Decimal(18,4)`) and FX snapshots (`Decimal(18,8)`), eliminating IEEE-754 floating-point rounding drift. |
| **Overdraft & Overpayment Guards** | Wallet debits, transfers, bill payments, and reversals block negative balances by default unless explicitly overridden; invoice receipts and loan repayments prevent overpayment. |
| **Idempotency & Immutable Reversals** | Financial submissions support idempotency keys to stop double charges. Posted transactions are never deleted; corrections create linked reversal entries preserving audit history. |
| **Multi-Tenant Hybrid RBAC** | Every record is scoped by workspace and portal type. Eight global system roles (36 permissions, 137 mappings) combine with custom roles and privilege-escalation checks. |
| **Formula-Safe Exports** | Download filtered **CSV** (UTF-8 BOM + spreadsheet formula neutralization that preserves pure negative decimals), styled multi-sheet **Excel (XLSX)**, and A4 **PDF** reports. |
| **SHA-256 Backups & Dry-Run Restore** | Tenant-scoped JSON exports exclude credentials and other tenants' data. Restores verify canonical SHA-256 integrity and run a zero-write dry-run preview before confirmation. |
| **Email Delivery with Fallback** | Transactional verification, password-reset, and invite emails support SMTP delivery (with provider fallback) and safe console-link previews during local development. |
| **Zero-FOUC Dark Mode & 6 Presets** | Cookie-backed SSR light/dark/system mode with 3 Home presets (*Warm Editorial*, *Obsidian & Gold*, *Botanical Sage*) and 3 Business presets (*Executive Navy*, *Graphite Steel*, *Ledger Emerald*). |
| **Command Palette (`Ctrl+K`)** | Keyboard-first navigation across permission-gated routes, quick portal/theme toggles, and instant preset switching. |
| **Print-Safe A4 Stationery** | Dedicated print stylesheet forces crisp pure-white paper and dark ink for invoices, receipts, and vouchers even when viewing the app in Dark Mode. |

---

## System Architecture

```mermaid
flowchart TB
    User["User Browser (Desktop / Mobile)"]
    Edge["Next.js 16 App Router + Route Guard (Vercel sin1)"]
    Auth["Better Auth Sessions + CSRF Origin Check"]
    RBAC["Workspace & Portal RBAC Guard (36 Permissions)"]

    Home["Home Portal (/home)"]
    Biz["Business Portal (/business)"]

    Ledger["Shared BigInt Decimal Ledger Engine"]
    Planning["Planning Engine (Budgets, Bills, Debts)"]
    Accounting["Accounting Engine (Invoices, Receipts, Vouchers, P&L)"]
    Services["Exports (CSV/XLSX/PDF), SHA-256 Backups & Email"]

    DB[("Serverless PostgreSQL (Pooled Runtime / Direct Ops)")]

    User --> Edge
    Edge --> Auth
    Auth --> RBAC
    RBAC --> Home
    RBAC --> Biz
    Home --> Planning
    Home --> Ledger
    Biz --> Accounting
    Biz --> Ledger
    Planning --> Ledger
    Accounting --> Ledger
    Home --> Services
    Biz --> Services
    Ledger --> DB
    Services --> DB
```

See [docs/architecture.md](docs/architecture.md) for the full breakdown of portal isolation, document-versus-ledger separation, and two-step voucher approval flow.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Framework** | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5 (strict) |
| **Styling & Design System** | Tailwind CSS v4, semantic CSS custom properties (8-point grid), `Bricolage Grotesque` + `Figtree` (`tabular-nums`) |
| **Database & ORM** | Serverless PostgreSQL (Singapore region), Prisma 7 with driver adapter |
| **Auth & Validation** | Better Auth 1.7 (email verification, password reset), Zod 4 |
| **Financial Arithmetic** | Custom zero-dependency `BigInt` minor-unit math (`Decimal(18,4)` / `Decimal(18,8)`) |
| **Exports, Backups & Email** | ExcelJS 4 (`.xlsx`), PDFKit (`.pdf`), RFC 4180 CSV, SHA-256 JSON backup/restore, Nodemailer 11 (SMTP) + Resend 6 fallback |
| **Hosting & Topology** | Vercel Production (`sin1` Singapore region) paired with co-located serverless PostgreSQL |

---

## Project Timeline (`S0` → `v1.0.0`)

```mermaid
flowchart LR
    S0["S0 / v0 (Dec 27): Foundation & Auth"] --> S1["S1 / v1 (Dec 27): Workspaces & RBAC"]
    S1 --> S2["S2 / v2 (Dec 28-29): Wallets & Ledger"]
    S2 --> S3["S3 / v3 (Dec 29-30): Home Planning"]
    S3 --> S4["S4 / v4 (Dec 30): Business Accounting"]
    S4 --> S5["S5 / v5 (Dec 30): Exports, Themes & v1.0.0"]
```

| Milestone | Version | Date (2026) | Summary |
| :--- | :--- | :--- | :--- |
| **Sprint 0** | `v0` | Dec 27 | Project blueprints, Next.js 16 scaffold, Prisma 7 schema, Better Auth, Liquid Glass auth shell, display/body typography |
| **Sprint 1** | `v1` | Dec 27 | Multi-tenant workspaces, SHA-256 invites, hybrid RBAC (36 permissions / 8 roles), append-only audit log, distinct portal shells |
| **Sprint 2** | `v2` | Dec 28–29 | Multi-currency wallets, categories, exact `BigInt` ledger, transfers, reversals, overdraft guard, comma-friendly decimal inputs |
| **Sprint 3** | `v3` | Dec 29–30 | Home budgets (Daily/Weekly/Monthly/Quarterly/Yearly/Custom), recurring bills, debts & loans with repayment tracking |
| **Sprint 4** | `v4` | Dec 30 | Sequential Business invoices, append-only receipts, 2-step approval vouchers, cash-basis P&L, AR aging, tax summary |
| **Sprint 5** | `v1.0.0` | Dec 30 | Tax-math audit, CSV/XLSX/PDF exports, SHA-256 backup/dry-run restore, SMTP email, Dark Mode, 6 presets, `Ctrl+K` palette, production launch |

Read the full narrative and design pivots in [docs/timeline-and-history.md](docs/timeline-and-history.md).

---

## Development Process (Overview)

FinPortal was built through a **spec-first, sprint-gated, AI-assisted engineering workflow**:

1. **Blueprints before code:** Locked business requirements, PRD, design rules, and RBAC matrix before scaffolding.
2. **Small, focused prompts:** Split every sprint into narrow 2–4 file batches to prevent regressions and drift.
3. **Living timeline log:** Maintained a concise shared handoff log so every session picked up exact context cleanly.
4. **Automated + human gates:** Every batch passed type-checking, linting, builds, and smoke tests—followed by manual end-to-end QA that surfaced real usability and domain improvements.
5. **Security & release isolation:** Separated development and schema-only production databases, piped secrets strictly via stdin/env, and published this clean documentation showcase separately from private source code.

Want to learn from or reuse this workflow for your own project? Read the full guide in **[docs/development-process.md](docs/development-process.md)**.

---

## Documentation Index

| Document | Contents |
| :--- | :--- |
| [docs/architecture.md](docs/architecture.md) | Dual-portal isolation, RBAC model, `BigInt` math, document vs. ledger separation, approval sequence diagram, cloud topology |
| [docs/timeline-and-history.md](docs/timeline-and-history.md) | Sprint-by-sprint evolution, key architectural decisions, and real-world pivots |
| [docs/development-process.md](docs/development-process.md) | Step-by-step engineering workflow, sprint loop diagram, reusable prompt template, and lessons for builders |
| [docs/testing-guide.md](docs/testing-guide.md) | Plain-English guide for testing the live app with sample data (6 quick scenarios) |
| [CHANGELOG.md](CHANGELOG.md) | Structured release history from `S0` through `v1.0.0` |
| [NOTICE.md](NOTICE.md) | Public documentation access and private proprietary source-code notice |

---

## Additional Information

- **Beta Testing Notice:** When trying the live deployment, please use sample or fictional numbers rather than real banking credentials or sensitive personal records.
- **Planned `v2` Roadmap (Optional Future Enhancements):**
  - Live FX exchange-rate API integration
  - Receipt image / document attachments
  - CSV bank statement import wizard with duplicate detection
  - Installable Progressive Web App (PWA) support
  - Automated scheduled recurring invoice generation
- **Author:** Muhammad Fahad Khan — [@khangfahad56-blip](https://github.com/khangfahad56-blip)
