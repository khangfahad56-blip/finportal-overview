# Development Process Guide — How I Built This & How You Can Too

Building a full-stack, multi-tenant finance application with AI coding tools fails quickly if you paste vague prompts like *"build me an accounting app."* Without structure, models invent conflicting conventions, mix floating-point math into currency totals, leak secrets, or break earlier screens every time a new feature lands.

This guide documents the **repeatable, sprint-gated workflow** used to take **FinPortal** from blank folder to a verified `v1.0.0` production release—designed so students and independent developers can reuse it on their own projects.

---

## The Repeating Sprint Loop

```mermaid
flowchart LR
    Plan["1. Plan & Lock Spec"] --> Scope["2. Scoped Batch (2-4 Files)"]
    Scope --> Auto["3. Automated Checks (Types / Lint / Build)"]
    Auto --> Manual["4. Manual End-to-End Test Gate"]
    Manual --> Pivot{"Issues or UX Friction?"}
    Pivot -- "Yes" --> Fix["Focused Polish Pass"]
    Fix --> Auto
    Pivot -- "No" --> Commit["5. Git Checkpoint + Timeline Log"]
    Commit --> Next["Next Sprint Batch"]
```

---

## Step-by-Step Engineering Workflow

### 1. Spec & Architecture First
Before creating a single feature page, lock down the non-negotiables in plain Markdown documents:
- **Business & Product Scope:** Define what is explicitly *in* v1 and what is *out* (avoiding scope creep like payroll or inventory management in a lean ledger).
- **Security & RBAC Matrix:** List every permission key and which roles may view, create, approve, or delete each entity.
- **Data Integrity Rules:** Decide up front how money is stored (fixed-precision decimals + `BigInt` math), how deletions work (soft-delete + immutable reversals), and how multi-tenancy is enforced.
- **Design System Rules:** Lock spacing scale (8-point grid), font pairing, above-the-fold laptop height limits, and color tokens before building screens.

### 2. Small, Non-Overlapping Sprint Prompts
Instead of requesting an entire module in one massive turn, every sprint was broken into tight batches (for example: *Validators & Domain Engine* → *API Routes Batch A* → *API Routes Batch B* → *Reusable UI Cards* → *Manager Components* → *Route Pages & Smoke Tests*).
- Each prompt explicitly listed **files allowed to touch** and **files forbidden to touch**.
- Smaller batches keep diffs easy to read, review, and roll back cleanly.

### 3. Multi-Tool AI Orchestration
Different coding tasks benefit from matching complexity to the right agent or model tier—saving both time and free-tier quotas:
- **Architecture, security engines, financial math & database changes:** Higher-reasoning model passes with explicit invariants and assertion tests.
- **Isolated UI components, theme tokens & documentation passes:** Fast, focused passes strictly bounded to 2–4 files.
- **Checkpoints & audits:** Dedicated verification turns that run type-checking, linting, builds, static scans, and HTTP smoke tests without mixing feature edits in the same step.

### 4. Living Timeline Log (Shared Memory)
A single chronological log file acted as shared memory across sessions and devices:
- Every completed batch appended a concise 3-bullet entry: *Files Created/Modified*, *What Works (with verification result)*, and *Next Step*.
- Whenever context filled up or work moved between machines, the next session read the log first and resumed cleanly with exact contracts—no guessing or re-reading the entire codebase.

### 5. Automated Gates + Human Test Gates
AI tools happily claim *"done"* after code compiles, even when a real workflow feels confusing or misses an edge case. Every sprint enforced **two separate gates**:
- **Automated Gate:** Strict TypeScript check (`0` errors), ESLint (`0` errors), full production build, static safety scan (no raw HTML injection, no floating-point money math, no accidental `alert`/`confirm`), and temporary unauthenticated HTTP redirect/401 smoke tests.
- **Human Manual Test Gate:** Actually clicking through the app as real roles—trying cross-currency transfers, negative balances, comma-formatted inputs, invoice overpayments, dark-mode printing, and restricted user logins. Every major polish pass (`S2-P`, `S3-P`, `S5-8`) came directly from real manual testing!

### 6. Production & Security Hygiene
- **Separate Databases:** Production runs on its own clean, non-expiring, schema-only database branch—never sharing test accounts or dev data.
- **Zero-Secret Terminal Hygiene:** Credentials and connection strings are piped strictly via memory/stdin into deployment secret stores rather than hardcoded, echoed, or committed.
- **Explicit Versioned Migrations:** Transition from development schema pushing to committed SQL migration diffs before holding live customer records.
- **Private Code, Public Docs:** Keep proprietary source code private while publishing clean architecture guides and engineering lessons openly.

---

## Reusable Sprint Prompt Template

Copy and adapt this template for any focused batch in your own full-stack project:

```text
Task: [Sprint-ID] — [Short Feature Name]

Context to read first:
- STATUS / timeline log
- Relevant schema, validator, and API contracts

Strict File Scope:
- CREATE / EDIT ONLY: [list 2-4 exact paths]
- DO NOT TOUCH: [database schema, unrelated portal, auth config, env files]

Goal & Invariants:
- [Concrete behavior expected]
- [Security / authorization rule]
- [Edge case or failure mode to handle explicitly]

Verification Required Before Finishing:
1. Run typecheck, lint, and build (all must exit 0).
2. Run a focused assertion/smoke check for the core logic or endpoints.
3. Confirm no secrets, temp scripts, or unrelated edits remain.
4. Append a 3-bullet summary (Files / What Works / Next Step) to the timeline log.
```

---

## 5 Common Mistakes Beginners Make with AI Coding Tools

1. **Asking for the whole app in one prompt** — Leads to tangled files, mismatched API shapes, and silent bugs. *Fix: Split into 2–4 file batches with exact contracts.*
2. **Skipping manual testing when the build passes** — Compilers never catch awkward UX, wrong currency labels, or confusing empty states. *Fix: Run a human test checklist at the end of every sprint.*
3. **Allowing floating-point math for money** — Looks fine on simple demos and breaks subtly on real invoices and taxes. *Fix: Store fixed-precision decimals and compute in integer minor units (`BigInt`).*
4. **No shared progress log** — Context resets force you to re-explain architecture repeatedly, causing drift. *Fix: Keep a concise 3-bullet-per-task timeline log in the repo.*
5. **Mixing dev data, secrets, and public repos** — One careless commit leaks database credentials or test records permanently. *Fix: Audit `.gitignore`, scan diffs before committing, and isolate public docs from private source code.*

---

## Quick Checklist to Reuse This Workflow

- [ ] Write a 1-page scope doc, RBAC matrix, and design rules before coding.
- [ ] Keep every AI prompt scoped to 2–4 files with explicit "do not touch" boundaries.
- [ ] Maintain a chronological 3-bullet timeline log after every task.
- [ ] Enforce type-check + lint + build + smoke test before committing.
- [ ] Run a real human end-to-end test after every sprint.
- [ ] Keep dev and production databases completely separate and audit for secrets before every push.
