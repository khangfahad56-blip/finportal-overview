# System Architecture Overview

This document explains the high-level architecture of **FinPortal v1.0.0** without exposing proprietary source code, SQL DDL, or deployment secrets.

---

## 1. Dual-Portal Multi-Tenant Isolation

Every data-bearing operation passes through three sequential gates before reaching any domain service:

1. **Session Verification:** Validates the signed HTTP-only session cookie via Better Auth, enforces verified email status, and verifies same-origin CSRF headers on all state-changing requests.
2. **Active Workspace Resolution:** Confirms the authenticated user holds an `ACTIVE` membership inside the requested non-deleted workspace and matches the expected portal type (`HOME` or `BUSINESS`). Cross-portal and cross-tenant lookups return `404` or `403` without leaking record existence.
3. **Permission & Scope Guard:** Checks the caller's live permission set (36 system permission keys across 8 global preset roles plus custom workspace roles) and applies wallet-visibility rules so `PRIVATE` wallets remain invisible to other members.

### Global System Role Matrix

| Portal | System Role | Permission Count | Typical Access |
| :--- | :--- | :---: | :--- |
| **Home** | `Head of Household` | 26 | Full household settings, invites, roles, audit log, shared/personal budgets, bills, debts, and ledger |
| **Home** | `Spouse` | 22 | Shared household planning, ledger operations, and member visibility |
| **Home** | `Parent` | 14 | Everyday household entries, permitted wallets, bills, and budget viewing |
| **Home** | `Grandparent` | 8 | Read-focused visibility across permitted household areas |
| **Home** | `Child` | 4 | Strictly scoped allowance/personal view; blocked from audit logs, settings, roles, and private wallets |
| **Business** | `Owner` | 29 | Full business settings, team invites, custom roles, audit log, approvals, backups, invoices, vouchers, and P&L |
| **Business** | `Accountant` | 25 | Invoices, receipts, vouchers, tax rates, contacts, reports, exports, and ledger operations |
| **Business** | `Staff` | 9 | Limited day-to-day operational access; blocked from financial approvals, audit logs, and admin settings |

Custom workspace roles can be created inside either portal, and a subset guard prevents anyone from granting permissions they do not personally hold.

---

## 2. Exact `BigInt` Minor-Unit Financial Math

Standard JavaScript floating-point numbers (`0.1 + 0.2 = 0.30000000000000004`) introduce rounding drift in accounting systems. FinPortal avoids floating-point arithmetic completely on monetary values:

- **Fixed-Scale Representation:** All currency amounts are parsed into scaled `BigInt` minor units matching `Decimal(18,4)` storage precision, and exchange-rate snapshots use `Decimal(18,8)` precision.
- **Canonical Sign Rule:** Every ledger entry stores a strictly positive amount (`> 0`) paired with an explicit direction (`IN` or `OUT`). Transfers generate two linked rows (source `OUT` and destination `IN`) under a shared transfer group ID.
- **Opening Balances Without Double-Counting:** Opening balances materialize as posted adjustment entries so recomputing a wallet balance from the ledger always matches the cached balance.
- **Multi-Currency Separation:** Balances, receivables aging, budgets, and tax summaries are always grouped strictly by currency code—different currencies are never summed into a misleading single number.
- **Comma-Friendly Input Normalization:** User inputs such as `50,000` or `1,250.50` are validated and normalized cleanly before reaching `BigInt` parsing, rejecting scientific notation, malformed commas, or stray characters.

---

## 3. Document vs. Ledger Separation

FinPortal keeps **commercial documents** distinct from **posted cash movements**:

- **Commercial Documents (`Invoices`, `Vouchers`):** Represent drafts, obligations, or pending approvals. Editing or deleting a `DRAFT` document never touches any wallet balance or P&L statement.
- **Ledger Entries (`Transactions`):** Represent immutable cash movements once `POSTED`. Posted transactions cannot be deleted; corrections create explicit linked `REVERSAL` entries preserving a permanent audit trail.
- **Sequential Numbering:** Document counters are scoped atomically per `(workspace, document type, year)` so concurrent creation never produces duplicate numbers (`INV-YYYY-NNNN`, `RCP-YYYY-NNNN`, `PV-YYYY-NNNN`, `RV-YYYY-NNNN`, `JV-YYYY-NNNN`).

### Sales Pipeline & 2-Step Voucher Approval Flow

```mermaid
sequenceDiagram
    actor Creator as "Owner / Accountant"
    actor Approver as "Owner (Approver)"
    participant Doc as "Document Layer (Invoice / Voucher)"
    participant Ledger as "Atomic Ledger Engine"
    participant Audit as "Append-Only Audit Log"

    Note over Creator,Doc: Sales Pipeline (Invoice -> Receipt)
    Creator->>Doc: Create Invoice (DRAFT, INV-YYYY-NNNN)
    Creator->>Doc: Issue Invoice (ISSUED)
    Doc->>Audit: Record invoice.issued
    Creator->>Doc: Record Payment Receipt (RCP-YYYY-NNNN, Idempotency Key)
    Doc->>Ledger: Post INCOME (IN) to matching-currency Wallet
    Ledger-->>Doc: Update paidAmount & status (PARTIAL / PAID)
    Ledger->>Audit: Record receipt & ledger entry

    Note over Creator,Audit: 2-Step Voucher Approval (PV / RV / JV)
    Creator->>Doc: Draft Voucher (DRAFT, PV/RV/JV)
    Approver->>Doc: Approve Voucher (APPROVED)
    Doc->>Audit: Record voucher.approved
    Approver->>Ledger: Post Voucher (Overdraft check on PAYMENT)
    Ledger-->>Doc: Mark Voucher POSTED & update Wallet (non-cash skip for JV)
    Ledger->>Audit: Record voucher.posted & wallet delta
```

---

## 4. Reporting & Accounting Basis

- **Cash-Basis P&L:** Profit & Loss summaries aggregate only `POSTED` ledger income and expenses within the requested period, excluding drafts, reversals, and internal transfers so revenue is never double-counted.
- **Receivables Aging:** Unpaid and partially paid issued invoices are bucketed per currency by days past due.
- **Tax-Label Isolation:** Output tax (from invoices) and input tax (from posted vouchers) are grouped strictly by `(currency, taxLabel)` so distinct taxes (for example `GST` vs. `WST`) never mix.

---

## 5. Export, Backup & Email Security

- **CSV Safety:** Uses RFC 4180 quoting, prepends a UTF-8 BOM so Excel renders currency symbols and Unicode names cleanly, and neutralizes spreadsheet formula-injection prefixes (`=`, `+`, `@`, tab, CR, and non-numeric `-`) while preserving pure negative decimal literals like `-500.00`.
- **Excel & PDF Generation:** Multi-sheet `.xlsx` workbooks preserve exact decimal strings (avoiding float conversion), frozen headers, and zebra striping. `.pdf` reports use A4 portrait/landscape layouts, repeating table headers, and `Page X of Y` footers. Every download enforces `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`.
- **Tamper-Checked Backups:** Workspace backups serialize strictly tenant-scoped records—never passwords, sessions, auth tokens, invite hashes, SMTP credentials, or other tenants' data. A canonical SHA-256 checksum wraps the data payload; any 1-byte modification fails dry-run verification. Restores require a clean preview followed by an exact confirmation phrase and run atomically with ID remapping.
- **Audit Redaction:** An append-only audit log records sensitive mutations and export/backup events while recursively redacting secret-like keys before persistence.
- **Email Delivery:** Prioritizes configured SMTP transport with an API fallback and safe terminal-link preview strictly disabled in production environments.

---

## 6. Cloud Topology

- **Application Compute:** Hosted on Vercel in the `sin1` (Singapore) region using Next.js 16 App Router serverless functions and edge route protection.
- **Database Co-Location:** Paired with serverless PostgreSQL in the matching Singapore region (`aws-ap-southeast-1`) to minimize round-trip latency across multi-query accounting dashboards.
- **Connection Split:** Runtime traffic uses a **pooled** TLS-verified connection string, while schema migrations and administrative seeding use a **direct** non-pooled connection string.
- **Environment Separation:** Production runs on a dedicated, non-expiring, schema-only database branch seeded strictly with baseline RBAC roles and zero test records.
