# DailyKhata: Traceability Matrix and Validation

| Field | Details |
| :--- | :--- |
| **Version** | 0.2 |
| **Date** | 27 December 2026 |
| **Status** | Draft |
| **Authors** | Saad Mughal |

## 1. Purpose and Scope

This matrix links every requirement in [`SRS.md`](SRS.md) to its Use Case(s) and User Story(ies) in [`USE_CASES_AND_USER_STORIES.md`](USE_CASES_AND_USER_STORIES.md), its data group(s) in [`DATA_AND_DATASETS.md`](DATA_AND_DATASETS.md), its screen(s) in [`UI_UX_DESIGN.md`](UI_UX_DESIGN.md), and its source section in [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md).

**Screen status note:** Admin Dashboard screens (`SC-013` to `SC-017e` and edge-case screens `STATE-01` to `STATE-10`) are designed and wired in Figma and documented in [`UI_UX_DESIGN.md`](UI_UX_DESIGN.md) Section 2. User app screens (`SC-001` to `SC-012`) use the pre-locked IDs from [`../guide/TEAM_PLAN.md`](../guide/TEAM_PLAN.md) Section 6.2; Zainab Ali Baig's Android wireframes and Figma prototype are pending merge into Section 1 of [`UI_UX_DESIGN.md`](UI_UX_DESIGN.md).

Test case (`TC-###`) columns will be added when `docs/TESTING_PLAN.md` is written.

---

## 2. Coverage Verification Summary

| Artefact Type | Defined Count | Mapped Count | Orphan / Missing Count | Status |
| :--- | :--- | :--- | :--- | :--- |
| Business Requirements (`BR-###`) | 6 | 6 | 0 | Complete |
| Functional Requirements (`FR-AREA-###`) | 72 | 72 | 0 | Complete |
| Non-Functional Requirements (`NFR-QUALITY-###`) | 17 | 17 | 0 | Complete |
| Use Cases (`UC-001` to `UC-023`) | 23 | 23 | 0 | Complete |
| User Stories (`US-001` to `US-024`) | 24 | 24 | 0 | Complete |
| Screens (User App: `SC-001` to `SC-012`; Admin: `SC-013` to `SC-017e`, `STATE-01` to `STATE-10`) | 37 | 37 | 0 | Complete (`SC-001` to `SC-012` prototype pending Zainab; Admin 25-screen prototype complete in Figma) |

---

## 3. Business Requirements Traceability

| Business Requirement | Statement | Requirement Areas | Use Case(s) | Source (`APP_OVERVIEW.md`) |
| :--- | :--- | :--- | :--- | :--- |
| `BR-001` | DailyKhata shall help people in Pakistan keep track of personal and household spending in PKR. | `AUTH`, `LEDGER` | `UC-001` to `UC-004`, `UC-010`, `UC-011` | Section 1 |
| `BR-002` | DailyKhata shall let Users add expenses from forms, text, voice and receipts, and check them before saving. | `ENTRY`, `OCR`, `CAT`, `COA` | `UC-005` to `UC-009` | Section 1, 2 |
| `BR-003` | DailyKhata shall help Users see where their money goes and how product prices change. | `LEDGER`, `PRICE` | `UC-010`, `UC-012` | Section 1, 2 |
| `BR-004` | DailyKhata shall help Users stay inside a monthly budget and set money aside for unpaid bills. | `BUD`, `BILL` | `UC-013`, `UC-014`, `UC-015` | Section 1, 2 |
| `BR-005` | DailyKhata shall let Users ask simple questions about their own spending. | `AI` | `UC-016` | Section 1 |
| `BR-006` | DailyKhata shall let Admins study group trends and look after the platform without seeing one person's records. | `ADMIN`, `ANLY`, `PRIV` | `UC-017` to `UC-023` | Section 2, 3.2 |

---

## 4. Functional Requirements Traceability (72 Requirements)

| Requirement | Title | Use Case(s) | User Story(ies) | Data Group(s) | Screen(s) | `APP_OVERVIEW.md` Section |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `FR-AUTH-001` | Registration | `UC-001` | `US-001` | User Account | `SC-001` (pending) | 4.1 |
| `FR-AUTH-002` | Consent to privacy policy and group statistics | `UC-001` | `US-001` | User Account | `SC-001` (pending) | 4.1, 4.2 |
| `FR-AUTH-003` | Email verification | `UC-001` | `US-001` | User Account | `SC-002` (pending) | 4.1 |
| `FR-AUTH-004` | Log in | `UC-002` | `US-002` | User Account | `SC-002` (pending) | 4.1 |
| `FR-AUTH-005` | Own data only | `UC-010` | `US-010` | All personal groups | `SC-003`, `SC-007` (pending) | 3.1, 16 |
| `FR-AUTH-006` | Profile and settings | `UC-003` | `US-003` | User Account, Areas | `SC-012` (pending) | 4.3 |
| `FR-AUTH-007` | Change password | `UC-003` | `US-003` | User Account | `SC-012` (pending) | 4.3 |
| `FR-AUTH-008` | Account deletion in the app | `UC-004` | `US-004` | All personal groups, Anonymous Statistics | `SC-012` (pending) | 4.3, 16 |
| `FR-AUTH-009` | Log out | `UC-002` | `US-002` | User Account | `SC-012` (pending) | 4.1 |
| `FR-AUTH-010` | Password reset | `UC-002`, `UC-003` | `US-002` | User Account | `SC-002` (pending) | 4.3 |
| `FR-AUTH-011` | Account deletion request on the web | `UC-004` | `US-004` | All personal groups, Anonymous Statistics | `SC-012` (pending) | 4.3, 16 |
| `FR-ENTRY-001` | Manual entry | `UC-005` | `US-005` | Expense, Expense Analytics Details | `SC-004` (pending) | 5, 5.1 |
| `FR-ENTRY-002` | Quick text entry | `UC-006` | `US-006` | Expense, Expense Analytics Details | `SC-004` (pending) | 5 |
| `FR-ENTRY-003` | Voice entry | `UC-007` | `US-007` | Expense, Expense Analytics Details | `SC-004` (pending) | 5 |
| `FR-ENTRY-004` | Draft review and Save | `UC-009` | `US-009` | Expense, Expense Analytics Details, Receipt Item | `SC-006` (pending) | 5, 5.2 |
| `FR-ENTRY-005` | Expense validation | `UC-005` | `US-005` | Expense | `SC-004`, `SC-006` (pending) | 5.1 |
| `FR-ENTRY-006` | Payment method | `UC-009` | `US-009` | Expense | `SC-006` (pending) | 5.1 |
| `FR-ENTRY-007` | Bill totals, discounts and tax | `UC-009` | `US-009` | Expense, Receipt Item | `SC-006` (pending) | 5.3 |
| `FR-ENTRY-008` | Possible duplicate warning | `UC-009` | `US-009` | Expense | `SC-006` (pending) | 5.3 |
| `FR-ENTRY-009` | Optional details and location source | `UC-009` | `US-009` | Expense Analytics Details, Areas | `SC-006` (pending) | 15 |
| `FR-ENTRY-010` | Expense analytics details | `UC-009` | `US-009` | Expense Analytics Details, Stores, Areas | `SC-006` (pending) | 15 |
| `FR-OCR-001` | Receipt image input | `UC-008` | `US-008` | Expense, Receipt Photo (optional) | `SC-005` (pending) | 5, 5.2 |
| `FR-OCR-002` | Read and keep original text | `UC-008` | `US-008` | Expense, Receipt Item | `SC-005`, `SC-006` (pending) | 5.2 |
| `FR-OCR-003` | Extract receipt details | `UC-008` | `US-008` | Expense, Expense Analytics Details, Receipt Item | `SC-005`, `SC-006` (pending) | 5.2, 15 |
| `FR-OCR-004` | Receipt review | `UC-009` | `US-009` | Expense, Expense Analytics Details, Receipt Item | `SC-006` (pending) | 5.2 |
| `FR-OCR-005` | Scan failure and timeout | `UC-008` | `US-008` | Expense | `SC-005` (pending) | 5.2, 16 |
| `FR-CAT-001` | Category suggestion and confirmation | `UC-006`, `UC-009` | `US-006`, `US-009` | Expense, Receipt Item, Catalogues | `SC-006` (pending) | 5.2, 6 |
| `FR-CAT-002` | Default categories | `UC-009`, `UC-021` | `US-009`, `US-021` | Catalogues (Categories) | `SC-006` (pending), `SC-017a` | 6 |
| `FR-COA-001` | Chart of Accounts | `UC-009`, `UC-021` | `US-009`, `US-021` | Catalogues (Chart of Accounts), Bookkeeping | `SC-017a` (hidden from Users) | 6 |
| `FR-COA-002` | Double-entry record | `UC-009`, `UC-011` | `US-009`, `US-011` | Bookkeeping, Expense | Hidden from Users | 6, 8 |
| `FR-LEDGER-001` | Expense history | `UC-010` | `US-010` | Expense | `SC-007` (pending) | 8 |
| `FR-LEDGER-002` | Search and filter | `UC-010` | `US-010` | Expense, Receipt Item, Catalogues | `SC-007` (pending) | 8 |
| `FR-LEDGER-003` | Edit and delete | `UC-011` | `US-011` | Expense, Receipt Item, Bookkeeping, Monthly Budget | `SC-007` (pending) | 8 |
| `FR-LEDGER-004` | Home screen | `UC-010` | `US-010` | Expense, Receipt Item, Monthly Budget, Upcoming Bill | `SC-003` (pending) | 8 |
| `FR-PRICE-001` | Receipt item records | `UC-012` | `US-012` | Receipt Item (15 fields), Catalogues | `SC-008` (pending) | 7.1, 7.2 |
| `FR-PRICE-002` | Product Ledger | `UC-012` | `US-012` | Receipt Item, Catalogues | `SC-008` (pending) | 7.3 |
| `FR-PRICE-003` | Unit price comparison | `UC-012` | `US-012` | Receipt Item | `SC-008` (pending) | 7.3 |
| `FR-BUD-001` | Manage budgets | `UC-013` | `US-013` | Monthly Budget, Catalogues | `SC-009` (pending) | 9 |
| `FR-BUD-002` | Budget progress | `UC-013` | `US-013` | Monthly Budget, Expense | `SC-003`, `SC-009` (pending) | 9 |
| `FR-BUD-003` | Budget alerts | `UC-013` | `US-013` | Monthly Budget, Expense | `SC-006`, `SC-009` (pending) | 9 |
| `FR-BUD-004` | Available to spend | `UC-013` | `US-013` | Monthly Budget, Expense, Upcoming Bill | `SC-003`, `SC-009` (pending) | 10 |
| `FR-BILL-001` | Manage upcoming bills | `UC-014` | `US-014` | Upcoming Bill, Catalogues | `SC-010` (pending) | 11 |
| `FR-BILL-002` | Unpaid bill is not an expense | `UC-014` | `US-014` | Upcoming Bill, Expense, Bookkeeping | `SC-003`, `SC-010` (pending) | 11 |
| `FR-BILL-003` | Overdue bills | `UC-014` | `US-014` | Upcoming Bill | `SC-010` (pending) | 11 |
| `FR-BILL-004` | Mark as paid | `UC-015` | `US-015` | Upcoming Bill, Expense | `SC-010`, `SC-006` (pending) | 5, 11 |
| `FR-AI-001` | Questions about own records | `UC-016` | `US-016` | Chat, Expense, Monthly Budget, Upcoming Bill | `SC-011` (pending) | 12 |
| `FR-AI-002` | Price comparison and saving suggestions | `UC-016` | `US-016` | Chat, Receipt Item | `SC-011` (pending) | 12 |
| `FR-AI-003` | Limits of the assistant | `UC-016` | `US-016` | Chat | `SC-011` (pending) | 12 |
| `FR-AI-004` | Chat history | `UC-016` | `US-016` | Chat | `SC-011` (pending) | 12, 15 |
| `FR-AI-005` | Assistant failure | `UC-016` | `US-016` | Chat | `SC-011` (pending) | 16 |
| `FR-ADMIN-001` | Admin accounts and login | `UC-017` | `US-017` | User Account (role=`admin`), Activity Log | `SC-013`, `SC-017e`, `STATE-03`, `STATE-06` | 3.2, 14 |
| `FR-ADMIN-002` | Shared lists | `UC-021` | `US-021` | Catalogues, Activity Log | `SC-017a`, `STATE-09` | 3.2, 15 |
| `FR-ADMIN-003` | Account status | `UC-022` | `US-022` | User Account (basic fields), Activity Log | `SC-017b`, `STATE-04`, `STATE-09` | 3.2 |
| `FR-ADMIN-004` | Activity log | `UC-023` | `US-023` | Admin Operational Data (Activity Log) | `SC-017c`, `STATE-04` | 14 |
| `FR-ADMIN-005` | Platform health | `UC-018` | `US-018` | Expense Analytics Details, Anonymous Statistics | `SC-015d` | 13.2 G |
| `FR-ADMIN-006` | Privacy limits | `UC-018` | `US-024` | Admin Operational Data (Privacy Settings) | `SC-017d`, `STATE-09` | 3.2, 14 |
| `FR-ADMIN-007` | Synthetic Demo Mode | `UC-018` | `US-018` | Synthetic Admin Demo Dataset | `SC-014a` to `SC-016`, `SC-017e` | 20 |
| `FR-ANLY-001` | Places | `UC-018` | `US-018` | Anonymous Statistics (Basket, Summary) | `SC-014a`, `SC-014b` | 13.2 A |
| `FR-ANLY-002` | Products and brands | `UC-018` | `US-018` | Anonymous Statistics (Item, Summary) | `SC-014a`, `SC-014c` | 13.2 B |
| `FR-ANLY-003` | Stores | `UC-018` | `US-018` | Anonymous Statistics (Basket, Summary) | `SC-014d` | 13.2 C |
| `FR-ANLY-004` | Time | `UC-018` | `US-018` | Anonymous Statistics (Basket, Summary) | `SC-015a` | 13.2 D |
| `FR-ANLY-005` | Spending and prices | `UC-018` | `US-018` | Anonymous Statistics (Basket, Item, Summary) | `SC-015b` | 13.2 E |
| `FR-ANLY-006` | Shopping habits | `UC-018` | `US-018` | Anonymous Statistics (Basket, Item, Summary) | `SC-015c` | 13.2 F |
| `FR-ANLY-007` | Chart information | `UC-018`, `UC-019` | `US-018`, `US-019` | Anonymous Statistics, Privacy Settings | `SC-014a` to `SC-016` | 13.4 |
| `FR-ANLY-008` | Custom Explorer | `UC-019` | `US-019` | Anonymous Statistics, Saved Report Filters | `SC-016`, `STATE-01`, `STATE-07` | 13.3 |
| `FR-ANLY-009` | Report export | `UC-020` | `US-020` | Anonymous Statistics, Activity Log | `SC-016`, `STATE-01`, `STATE-02`, `STATE-09` | 13.3 |
| `FR-PRIV-001` | No personal access for Admins | `UC-017`, `UC-018`, `UC-022` | `US-018` | Personal vs Anonymous Zone Isolation | `SC-013` to `SC-017e`, `STATE-03`, `STATE-05`, `STATE-10` | 3.2, 14 |
| `FR-PRIV-002` | Minimum group size | `UC-018`, `UC-019`, `UC-020` | `US-018`, `US-019`, `US-020` | Anonymous Statistics, Privacy Settings | `SC-014a` to `SC-016`, `SC-017d`, `STATE-01`, `STATE-02` | 14 |
| `FR-PRIV-003` | Protection from working out hidden values | `UC-018`, `UC-019`, `UC-020` | `US-018`, `US-019` | Anonymous Statistics, Privacy Settings | `SC-014a` to `SC-016`, `SC-017d`, `STATE-01`, `STATE-07` | 14 |
| `FR-PRIV-004` | Anonymous statistics data | `UC-018`, `UC-020` | `US-018` | Anonymous Statistics (Basket, Item) | `SC-014a` to `SC-016`, `SC-017d` | 14 |
| `FR-PRIV-005` | Deleted data leaves statistics | `UC-004`, `UC-011` | `US-004` | Anonymous Statistics, Expense, User Account | `SC-007`, `SC-012` (pending) | 14 |
| `FR-PRIV-006` | Outside services | `UC-007`, `UC-016` | `US-007` | Chat, Expense Analytics Details | `SC-004`, `SC-005`, `SC-011` (pending) | 16 |

---

## 5. Non-Functional Requirements Traceability (17 Requirements)

| Requirement | Title | Use Case(s) | User Story(ies) | Data Group(s) / Asset | Screen(s) | `APP_OVERVIEW.md` Section |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `NFR-SEC-001` | Password storage and length | `UC-003` | `US-003` | User Account | `SC-001`, `SC-002`, `SC-012` (pending) | 16 |
| `NFR-SEC-002` | User session limits | `UC-002` | `US-002` | User Account | `SC-002` (pending) | 16 |
| `NFR-SEC-003` | Login protection | `UC-002` | `US-002` | User Account | `SC-002` (pending) | 16 |
| `NFR-SEC-004` | Data in transit, code and logs | `UC-002`, `UC-023` | `US-002` | All groups, Activity Log | `SC-002` (pending), `SC-013`, `SC-017c`, `SC-017e` | 16 |
| `NFR-SEC-005` | Upload and isolation safety | `UC-008`, `UC-016` | `US-008` | Expense, Receipt Item, Chat | `SC-005`, `SC-011` (pending) | 16 |
| `NFR-SEC-006` | Admin session and query limits | `UC-017` | `US-017` | User Account (role=`admin`), Activity Log | `SC-013`, `SC-017e`, `STATE-03`, `STATE-06`, `STATE-07` | 14, 16 |
| `NFR-PERF-001` | Response time | `UC-010` | `US-010` | Load target (10 x 1,000 expenses) | `SC-003`, `SC-007` (pending) | 16 |
| `NFR-PERF-002` | Outside service feedback | `UC-008`, `UC-016` | `US-008` | Expense, Chat | `SC-005`, `SC-011` (pending) | 16 |
| `NFR-PERF-003` | Admin chart summaries | `UC-018` | `US-018` | Pre-aggregated Daily Summary | `SC-014a` to `SC-015d`, `STATE-08` | 16 |
| `NFR-PERF-004` | Receipt reading accuracy | `UC-008` | `US-008` | 20-Receipt Test Set | `SC-005` (pending) | 16 |
| `NFR-USAB-001` | Task completion | `UC-005` | `US-005` | 5-user trial target | `SC-004`, `SC-006`, `SC-007` (pending) | 16 |
| `NFR-USAB-002` | Screen size and text | `UC-010` | `US-010` | Android UI layout | `SC-001` to `SC-012` (pending) | 16 |
| `NFR-COMP-001` | Devices | `UC-010` | `US-010` | Android 11+, 4 GB RAM target | `SC-001` to `SC-012` (pending) | 16 |
| `NFR-COMP-002` | Replaceable services | `UC-008` | `US-008` | OCR, voice, AI, storage interfaces | Cross-cutting | 16 |
| `NFR-REL-001` | Safe failure and retry | `UC-009` | `US-009` | Expense, Bookkeeping | `SC-006` (pending) | 16 |
| `NFR-REL-002` | Deletion timing | `UC-004`, `UC-011` | `US-004` | All personal groups, Anonymous Statistics | `SC-007`, `SC-012` (pending) | 16 |
| `NFR-REL-003` | Assistant calculation accuracy | `UC-016` | `US-016` | AI Evaluation Set (3x repeated) | `SC-011` (pending) | 16 |
