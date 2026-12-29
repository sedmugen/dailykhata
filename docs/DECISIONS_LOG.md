# DailyKhata: Decisions and Change Log

| Field | Details |
| :--- | :--- |
| **Version** | 0.3 |
| **Date** | 29 December 2026 |
| **Status** | Draft |
| **Authors** | Saad Mughal |

## 1. Purpose

This log records major scope, documentation, workflow and technical decisions for **DailyKhata**, per Section 9 of [`../guide/DOCUMENTATION_STANDARD.md`](../guide/DOCUMENTATION_STANDARD.md). Product-level changes must be updated in [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) first and then recorded here.

---

## 2. Decisions Register

| ID | Date | Status | Decision | Reason | Affected Documents |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DEC-001` | 25 December 2026 | **Proposed** | Use screen codes `SC-001` to `SC-012` (User Android app) and `SC-013` to `SC-017` (Admin Dashboard desktop). | `guide/DOCUMENTATION_STANDARD.md` defines `BR`, `FR`, `NFR`, `UC`, `US` and `TC` codes, but not screen codes. Pre-locked screen IDs enable parallel work and clean traceability. | `guide/TEAM_PLAN.md`, `docs/UI_UX_DESIGN.md`, `docs/TRACEABILITY_MATRIX.md` |
| `DEC-002` | 26 December 2026 | **Proposed** | Adopt the **Incremental** software development process model, mapping the six build steps in `guide/APP_OVERVIEW.md` Section 20 to six increments. | Fits a four-student, two-semester team managing a large Version 1 scope while enabling early supervisor review and controlled fallback from Step 6 backwards. Pending formal team and supervisor sign-off. | `docs/SRS.md` Section 4 (`docs/SDS_ARCHITECTURE.md` later) |
| `DEC-003` | 26 December 2026 | **Proposed** | Include an external **Email service** actor in account registration, password reset and Admin password-reset actions. | Required to support email verification (`FR-AUTH-003`), forgotten password resets (`FR-AUTH-010`) and Admin-initiated reset links (`FR-ADMIN-003`). Provider selection remains open. | `docs/USE_CASES_AND_USER_STORIES.md`, `docs/DATA_AND_DATASETS.md` |
| `DEC-004` | 25 December 2026 | **Approved** | Exclude Section 17 **Optional** features (`LOC` Urdu, `EXP` User exports, saved receipt photo archive, etc.) from Deliverable 4, while keeping **Admin** `CSV` and `PDF` report export as **Must Have**. | Matches `guide/APP_OVERVIEW.md` Sections 13.3 and 17 and `guide/DOCUMENTATION_STANDARD.md` Section 5. Prevents scope creep across the four Deliverable 4 work packages. | `guide/TEAM_PLAN.md`, `docs/SRS.md`, `docs/USE_CASES_AND_USER_STORIES.md`, `docs/DATA_AND_DATASETS.md`, `docs/UI_UX_DESIGN.md` |
| `DEC-005` | 25 December 2026 | **Approved** | Adopt the **Two-Branch Git Workflow** (`main` protected for milestone PRs + `develop` integration branch + short-lived task branches). | Keeps day-to-day Git simple for teammates while protecting the submission baseline on `main`. | `CONTRIBUTING.md`, `README.md`, `guide/TEAM_PLAN.md` |
| `DEC-006` | 27 December 2026 | **Proposed** | Reconcile two minor cross-document mappings during integration: (a) link `FR-AUTH-010` (password reset) to both `UC-002` (entry from login) and `UC-003` (account management flow), and (b) link `FR-ADMIN-006` / `US-024` (raising privacy limits) to `UC-018` until the team decides whether a dedicated use case is needed. (Screen mapping superseded by `DEC-008`.) | Resolves the open mapping questions raised in Aleeza's `docs/SRS.md` (`FR-ADMIN-006`) and `US-024`, and keeps Khadijah's 23 pre-locked use cases intact without renumbering. | `docs/SRS.md`, `docs/USE_CASES_AND_USER_STORIES.md`, `docs/UI_UX_DESIGN.md`, `docs/TRACEABILITY_MATRIX.md` |
| `DEC-007` | 27 December 2026 | **Proposed** | Adopt the **Ledger Craft** visual direction and maintain a dedicated **Admin Dashboard** Figma file (`r1JJ9FwNdLEgDEyIASHW4M`, 25 screens covering `SC-013` to `SC-017e` and `STATE-01` to `STATE-10`), while Zainab Ali Baig designs the Android User app (`SC-001` to `SC-012`) separately. (Separate Figma file superseded by `DEC-009`.) | Separates the desktop analytics/governance product from the mobile expense app so both teammates can work independently without Figma conflicts while keeping a shared requirement baseline. | `docs/UI_UX_DESIGN.md`, `docs/TRACEABILITY_MATRIX.md` |
| `DEC-008` | 27 December 2026 | **Proposed** | Expand the Admin Dashboard screen set: (a) move raise-only privacy threshold controls (`FR-ADMIN-006`, `US-024`) out of `SC-014` into dedicated governance screen `SC-017d: Privacy Limits`; (b) add `SC-017e: Admin Profile & Settings` opened via the top-right `SM Admin` profile cluster (instead of triggering session expiry); and (c) document 10 explicit system and edge-case screens (`STATE-01` to `STATE-10`, including `STATE-05` HTTP 404). | Improves clarity and governance separation for privacy limits, fixes account-button navigation UX, and captures failure, lockout, rate-limit, loading, confirmation, and responsive states explicitly in both Figma and documentation. Updates the screen mapping in `DEC-006`. | `docs/UI_UX_DESIGN.md`, `docs/TRACEABILITY_MATRIX.md` |
| `DEC-009` | 29 December 2026 | **Proposed** | Keep the User app and the Admin Dashboard in one shared Figma file, [DailyKhata](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5), with three pages: `01 Design System`, `02 User App (Android 360px)` and `03 Admin Dashboard (1440px)`. The earlier Admin-only file (`r1JJ9FwNdLEgDEyIASHW4M`) is no longer the reference. | Gives both products the same colours and components, gives reviewers one link, and matches the shared file planned in `guide/TEAM_PLAN.md`. Replaces the separate-file part of `DEC-007`. | `docs/UI_UX_DESIGN.md`, `docs/TRACEABILITY_MATRIX.md`, `guide/TEAM_PLAN.md` |

---

## 3. Consolidated Open Questions (`TO BE DECIDED`)

Open questions are maintained in their source documents and indexed here so the team and supervisor can resolve them together:

| Source Document | Open Items Summary |
| :--- | :--- |
| [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) (Section 21) | 14 detailed product rules awaiting final team confirmation (login, web deletion, statistics notice, payment labels, future dates, discount/tax rules, bills in Available to spend, 80%/100% alerts, chat retention, privacy thresholds, Admin controls, receipt area/time extraction, build order, default categories). |
| [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) (Section 19) | Technology stack choices still open: mobile framework (Flutter vs React Native), server (Python FastAPI vs Node.js), database (PostgreSQL vs SQLite with isolated Admin DB account), OCR (Google Cloud Vision vs Tesseract), voice-to-text, AI model (Google Gemini candidate), hosting and file storage. |
| [`SRS.md`](SRS.md) (Section 5) | 20 requirement-level questions (unverified login/link expiry, suspended login message, display name rules, deletion confirmation & web identity check, uncategorised fallback, category/list deletion impact, min > max filter, zero budget & no-budget display, past-dated new bills, Admin password/2-step method/query limit, failed deletion retry, declined external-service notice, failed summary refresh, older Android behaviour, supervisor feedback on process model, and `FR-ADMIN-006` use case). |
| [`USE_CASES_AND_USER_STORIES.md`](USE_CASES_AND_USER_STORIES.md) | Web deletion identity verification (`UC-004`), Admin additional password rules (`UC-017`), and which use case should own raising privacy limits (`US-024`). |
| [`DATA_AND_DATASETS.md`](DATA_AND_DATASETS.md) (Section 7) | Database engine, storage volume estimate, and source/licence/preparation process for the 20 clear English printed receipts test set. |
| [`UI_UX_DESIGN.md`](UI_UX_DESIGN.md) (Sections 1 & 2) | The User app (`SC-001` to `SC-012`) and Admin Dashboard (`SC-013` to `SC-017e` and `STATE-01` to `STATE-10`) prototypes are complete and linked in one Figma file. Pending: the six User app questions in Section 1.6, team sign-off on the **Proposed** `Ledger Craft` visual direction, and confirmation of the `SC-017a` in-use catalogue deletion policy. |
