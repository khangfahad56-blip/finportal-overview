# Live Testing Guide

Welcome! This plain-English guide helps visitors, reviewers, and instructors explore **[FinPortal](https://finportal.vercel.app)** safely using sample numbers.

![FinPortal v1.0.0 Preview](../assets/finportal-showcase.jpg)

> **Important:** Please use **fictional / sample data** only during testing (for example, `"Demo Household"` or `"Sample Store"`). Never enter real bank account credentials or sensitive personal financial records.

---

## Everyday Terms (Quick Reference)

- **Workspace:** An isolated container for either a family (**Home Portal**) or a company (**Business Portal**). Data never crosses between workspaces.
- **Wallet:** A place where money sits—such as Cash, Bank Account, or Mobile Wallet—with its own currency (`PKR`, `USD`, etc.).
- **Invoice:** A bill you send to a customer listing items, quantities, discounts, and tax. Draft invoices never change your wallet balance.
- **Receipt:** Official proof that a customer paid all or part of an invoice. Recording a receipt updates your wallet balance and marks the invoice `PARTIAL` or `PAID`.
- **Voucher:** An internal business record for money going out (`PAYMENT`), money coming in (`RECEIPT`), or a non-cash adjustment (`JOURNAL`). Vouchers move through a 2-step flow: **Draft → Approved → Posted**.
- **Cash-Basis P&L (Profit & Loss):** Shows real money actually received versus real money actually spent in a chosen period—so unpaid invoices are tracked separately instead of double-counted.

---

## 6 Quick Test Scenarios

### 1. Account & Workspace Isolation
1. Create an account on the live app and verify your email using the link sent to your inbox.
2. On the Workspace Hub, create one **Home** workspace (for example, `"Demo Household"`) and one **Business** workspace (for example, `"Sample Store"`).
3. Switch between `/home` and `/business`—notice how each portal has its own distinct layout, navigation, and typography.

### 2. Comma-Friendly Inputs, Transfers & Overdraft Protection
1. Inside either portal, create two wallets (e.g., `Cash` in `PKR` with opening balance `50,000`, and a second wallet in `PKR` or `USD`).
2. Try logging an expense larger than your available balance (e.g., `999,999`). Confirm FinPortal **blocks the overdraft** by default and asks for explicit confirmation before allowing a negative balance.
3. Transfer an amount between wallets and notice how balances stay exact across both legs.

### 3. Home Planning (Budgets, Bills & Loans)
1. Open `/home/budgets` and create a budget using **Monthly**, **Weekly**, or a **Custom Date Range**.
2. Add an expense in that category and watch the progress bar and remaining amount update accurately.
3. Open `/home/bills` to add a recurring bill, and `/home/debts` to log a sample loan (`Owed to me` or `I owe`) and test a partial repayment (notice overpayment is blocked).

### 4. Business Invoicing, Receipts & 2-Step Vouchers
1. Open `/business/invoices`, create a draft invoice for `"Sample Customer"` with a tax percentage (e.g., `18% GST`), and issue it.
2. Record a **partial receipt** first, verify the invoice updates to `PARTIAL`, then record the remaining amount to mark it `PAID`.
3. Open `/business/vouchers`, draft a `PAYMENT` voucher, approve it, post it to a wallet, and try **Print**—notice the print preview stays crisp white paper even in Dark Mode.

### 5. Reports & Formula-Safe Exports
1. Open `/business/reports` to review the cash-basis P&L, per-currency Receivables Aging, and Tax Summary.
2. Download a **CSV**, **Excel (XLSX)**, or **PDF** export from Transactions, Invoices, Vouchers, or Reports and confirm multi-page PDF footers and clean column alignment.

### 6. Themes, Command Palette & Safe Backup Preview
1. Press **`Ctrl+K`** (or **`Cmd+K`**) to open the Command Palette. Switch between **Light / Dark / System** mode and try the 3 portal-specific color presets.
2. Open **Settings → Data Exports & Backups**, download a JSON backup, and re-upload it using **Validate & Preview (Dry Run)** to see the SHA-256 verification badge and record summary without overwriting your workspace.

---

## Submitting Feedback

If you spot a visual glitch, edge case, or usability improvement while testing:
- Note the **portal** (`/home` or `/business`), **page name**, **active theme** (Light/Dark + preset), and **steps to reproduce** (with sample numbers only—never share passwords or private data).
- Share feedback directly with **Muhammad Fahad Khan** via [GitHub (@khangfahad56-blip)](https://github.com/khangfahad56-blip).
