# DailyKhata: Screens and Navigation

| Field | Details |
| :--- | :--- |
| **Version** | 0.2 |
| **Date** | 27 December 2026 |
| **Status** | Draft |
| **Authors** | Saad Mughal (Section 2; Section 1 pending Zainab Ali Baig) |

---

## 1. User App Wireframes (Android)

<!-- Section 1 (User App Wireframes, SC-001 to SC-012) is owned by Zainab Ali Baig on branch docs/d4-user-prototype and will be merged here when completed. -->

**Status:** Pending Zainab Ali Baig (`docs/d4-user-prototype`). Pre-locked screen IDs from [`../guide/TEAM_PLAN.md`](../guide/TEAM_PLAN.md) Section 6.2 are listed below for traceability:

| Code | Screen | Linked UC(s) |
| :--- | :--- | :--- |
| `SC-001` | Register, privacy policy, group statistics notice and I agree | `UC-001` |
| `SC-002` | Email verification, log in and password reset | `UC-001`, `UC-002` |
| `SC-003` | Home | `UC-010` |
| `SC-004` | Manual, quick text and voice entry | `UC-005`, `UC-006`, `UC-007` |
| `SC-005` | Receipt capture and loading | `UC-008` |
| `SC-006` | Draft review | `UC-009` |
| `SC-007` | History, search, edit and delete | `UC-010`, `UC-011` |
| `SC-008` | Product Ledger | `UC-012` |
| `SC-009` | Budgets and Available to spend | `UC-013` |
| `SC-010` | Upcoming bills and Mark as paid | `UC-014`, `UC-015` |
| `SC-011` | Personal Money Assistant | `UC-016` |
| `SC-012` | Account and account deletion | `UC-003`, `UC-004` |

---

## 2. Admin Dashboard Design and Figma Prototype (Desktop)

This section specifies the **15 core desktop screens** (`SC-013` to `SC-017e`) and **10 system and edge-case screens** (`STATE-01` to `STATE-10`) for the separate **Admin Dashboard** website (`/admin/*`). They satisfy [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) Sections 3.2, 13, 14, 15, 16 and 20.

Nothing described in this section is built in application code yet. All layouts below document the interactive Figma prototype created on branch `docs/ui-ux-redesign` for team and supervisor review.

- **Figma File (Admin Dashboard only):** [DailyKhata - Admin Dashboard](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M)
- **Design System Page:** [`01 Design System`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=0-1)
- **Prototype Page:** [`02 Admin Dashboard (1440px)`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=2-2)
- **Prototype Start Node:** [`SC-013`: Admin Sign In](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=6-2) (Flow: `DailyKhata Admin Dashboard`, `25` screens, `329` clickable interactions, `DISSOLVE 0.15s EASE_OUT`)
- **Scope Boundary:** The Android User app (`SC-001` to `SC-012`) is designed separately by Zainab Ali Baig in Section 1 and is not included in this Figma file.

### 2.1 Visual Design Direction and Design System (`Ledger Craft`, **Proposed**)

The **Ledger Craft** visual direction (**Proposed**, pending formal team and supervisor sign-off) avoids generic gradients and heavy shadows in favour of flat hairline borders, warm paper contrast, a grounded dark slate navigation rail, and tabular monospace figures inspired by real accounting ledgers.

Table 1 lists the core semantic colour tokens configured in the Figma `Semantic` variable collection (`01 Design System`).

**Table 1: Core Colour Tokens (Admin Dashboard, Proposed)**

| Token | Value | Usage |
| :--- | :--- | :--- |
| `bg/canvas` | `#F8F7F4` | Main desktop page background behind cards |
| `bg/surface` | `#FFFFFF` | Cards, tables, top bar, modals and inputs |
| `bg/sunken` | `#EEECE7` | Table headers, secondary pills, footer strip and loading skeletons |
| `bg/rail` | `#141918` | Persistent `240px` left navigation rail |
| `bg/rail-active` | `#1D2B27` | Active left-rail navigation row background |
| `bg/brand` | `#0F6A56` | Primary actions, brand mark and circular Admin avatar |
| `bg/brand-subtle` | `#E6F2EE` | Active governance tabs, policy callouts and active Admin cluster pill |
| `bg/positive-subtle` | `#E8F3EC` | Healthy service badges, success toasts and pipeline OK banners |
| `bg/warning-subtle` | `#FBF2E1` | **Synthetic Demo Mode** banner, guardrail blocks and delayed refresh warnings |
| `bg/danger-subtle` | `#F9EAEA` | `403 Forbidden`, `HTTP 503` offline, auth lockout and destructive notices |
| `bg/suppressed` | `#EEF0F2` | Locked controls and `"Hidden for privacy"` pills (never shown as `0`) |
| `border/default` | `#E2DFD7` | Standard `1px` hairline card and table divider border |
| `text/primary` | `#1A1E1C` | Headings, KPI figures and primary table values |
| `text/secondary` | `#525855` | Card summaries, descriptions and secondary labels |
| `text/muted` | `#6B7073` | Captions, metadata, coverage lines and footer notices |

Table 2 summarises the typography styles, layout spacing, corner radii and reusable Figma components shared across all `25` screens.

**Table 2: Typography, Layout Rules and Reusable Components**

| Category | Specification | Notes |
| :--- | :--- | :--- |
| UI Font | `Inter` (`Regular`, `Medium`, `Semi Bold`, `Bold`) | Headings, navigation, forms, badges and prose |
| Numeric / Code Font | `JetBrains Mono` (`Regular`, `Medium`, `Bold`) | Timestamps, route paths, counts, prices, filters and audit snapshots |
| Spacing Scale | `4`, `8`, `12`, `16`, `20`, `24`, `32` px | Bound to Figma `Spacing` variables |
| Corner Radius | `6`, `8`, `10`, `24`, `9999` px | Flat cards (`8px`), buttons/inputs (`6px`), Admin avatar (`28x28`, `9999px`) |
| Effect Style | `Elevation/Popover` | Used only on overlay modals such as `STATE-03` |
| Reusable Components | `Button`, `Badge`, `NavItem`, `FormField`, `KPICard`, `DemoBanner` | Maintained as component sets/components on `01 Design System` |
| Desktop Shell Grid | `1440 x 900` px (`240px` rail + `1200px` main column) | Minimum supported width `1024px`; narrower screens display `STATE-10` |

### 2.2 Navigation Flow and Privacy Boundary

Figure 1 shows how an **Admin** authenticates through the two-step sign-in screen (`SC-013`), enters the persistent desktop shell (`13` left-rail views plus the top-right `SM Admin` profile cluster), switches to account settings or any edge-case screen (`SC-017e` and `STATE-01` to `STATE-10`), and reads only pre-aggregated anonymous summaries verified by the single privacy checkpoint while every action is written to the immutable Audit Log.

```mermaid
flowchart LR
    Login["SC-013: Admin Sign In\n(2-Step Auth + 15m Timeout)"] --> Shell["Admin Desktop Shell\n(13-Item Left Rail + Top Bar)"]
    Shell --> S14["SC-014a to SC-014d\nOverview, Geography,\nProducts & Brands, Stores"]
    Shell --> S15["SC-015a to SC-015d\nTiming, Spending & Prices,\nBehaviour & Baskets, Quality"]
    Shell --> S16["SC-016: Custom Explorer\n& CSV/PDF Export"]
    Shell --> S17["SC-017a to SC-017d\nCatalogues, Account Status,\nAudit Log, Privacy Limits"]
    Shell --> S17e["SC-017e: Admin Profile\n& Settings (SM Admin)"]
    S17e --> States["STATE-01 to STATE-10\nQA Switcher: Blocked, 503, 403,\n404, 429, Lockout, Loading, Mobile"]
    S17e -->|Sign Out Now| Login
    S14 --> Privacy["Single Privacy Checkpoint\n(k>=10 users, >=20 purchases)"]
    S15 --> Privacy
    S16 --> Privacy
    S17d -.->|Raise only, floor >=5| Privacy
    S14 --> Audit["Append-Only Audit Log\n(SC-017c)"]
    S15 --> Audit
    S16 --> Audit
    S17 --> Audit
    S17e --> Audit
```

**Figure 1: Admin Dashboard Desktop Navigation, Settings and Privacy Boundary**

**Hard separation guarantee:** No Admin screen or API can read an individual User's expenses, receipts, photos, notes, budgets, upcoming bills or chats. Requests from Admin logins to personal User endpoints return `403 Forbidden` (`FR-PRIV-001`). The Admin Dashboard reads isolated, daily pre-aggregated anonymous summary tables using a separate read-only database account.

### 2.3 Mandatory 4-Element Chart Card Standard (`FR-ANLY-007`)

Every chart and table on `SC-014a` to `SC-014d`, `SC-015a` to `SC-015d` and `SC-016` includes the four mandatory elements defined in Section 13.4 of [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md), summarised in Table 3.

**Table 3: Mandatory Elements on Every Admin Chart and Table Card**

| # | Element | Purpose | Example from Prototype |
| :--- | :--- | :--- | :--- |
| 1 | Plain English Summary | States the main takeaway in one short sentence | `"DHA averages Rs. 3,420 per basket, 29% higher than Johar Town (Rs. 2,650)."` |
| 2 | Active Filters and Time Period | Shows exact scope behind the figures | `"Filters: Lahore · Area window >= 7d · Last 30 days"` |
| 3 | Data Coverage Percentage | Shows what share of records carried the required field | `"Coverage: 64% of receipts recorded an area"` |
| 4 | Privacy and Rounding Note | Explains suppressed cells and rounding (`*` = nearest 5) | `"Hidden cells never show as 0. Model Town (<10u) and Gulberg (secondary) suppressed."` |

Whenever generated sample data is shown (Lahore areas DHA Lahore, Bahria Town and Johar Town), the top bar displays the persistent amber **`SYNTHETIC DEMO MODE`** badge (`FR-ADMIN-007`), alongside `Refreshed daily · 04:00 PKT`, the active threshold pill (`k >= 10u / >= 20p`), and the circular `28x28` `SM Admin` profile button.

### 2.4 Admin Dashboard Core Screen Inventory (`SC-013` to `SC-017e`)

Table 4 maps all **15 core desktop screens** in the Figma prototype to their deep links, Use Cases, User Stories, requirements and source sections in `guide/APP_OVERVIEW.md`.

**Table 4: Admin Dashboard Core Screen Inventory (15 Screens)**

| Code | Screen | Figma Link | Linked UC(s) | Linked US(s) | Linked Requirements | `APP_OVERVIEW.md` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SC-013` | Admin Sign In (2-Step Auth) | [Node `6-2`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=6-2) | `UC-017` | `US-017` | `FR-ADMIN-001`, `FR-PRIV-001`, `NFR-SEC-004`, `NFR-SEC-006` | 3.2, 14 |
| `SC-014a` | Overview and Market Pulse | [Node `6-73`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=6-73) | `UC-018` | `US-018` | `FR-ANLY-001`, `FR-ANLY-002`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.1, 13.2, 13.4, 20 |
| `SC-014b` | Geography (Places) | [Node `14-93`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=14-93) | `UC-018` | `US-018` | `FR-ANLY-001`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 A, 13.4, 14 |
| `SC-014c` | Products and Brands | [Node `14-393`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=14-393) | `UC-018` | `US-018` | `FR-ANLY-002`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 B, 13.4, 14 |
| `SC-014d` | Stores | [Node `14-727`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=14-727) | `UC-018` | `US-018` | `FR-ANLY-003`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 C, 13.4, 14 |
| `SC-015a` | Timing | [Node `16-120`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=16-120) | `UC-018` | `US-018` | `FR-ANLY-004`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 D, 13.4 |
| `SC-015b` | Spending and Prices | [Node `16-531`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=16-531) | `UC-018` | `US-018` | `FR-ANLY-005`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 E, 13.4 |
| `SC-015c` | Behaviour and Baskets | [Node `23-143`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=23-143) | `UC-018` | `US-018` | `FR-ANLY-006`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 F, 13.4 |
| `SC-015d` | Platform Quality and Health | [Node `23-423`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=23-423) | `UC-018` | `US-018` | `FR-ADMIN-005`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001`, `NFR-PERF-003` | 13.2 G, 16 |
| `SC-016` | Custom Explorer and Export | [Node `8-43`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=8-43) | `UC-019`, `UC-020` | `US-019`, `US-020` | `FR-ANLY-007`, `FR-ANLY-008`, `FR-ANLY-009`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004` | 13.3, 13.4, 14 |
| `SC-017a` | Shared Catalogues and Aliases | [Node `24-170`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=24-170) | `UC-021` | `US-021` | `FR-ADMIN-002`, `FR-CAT-002`, `FR-COA-001`, `FR-PRIV-001` | 3.2, 6, 15 |
| `SC-017b` | Account Status and Support | [Node `24-436`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=24-436) | `UC-022` | `US-022` | `FR-ADMIN-003`, `FR-PRIV-001` | 3.2, 14 |
| `SC-017c` | Immutable Audit Log | [Node `25-197`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=25-197) | `UC-023` | `US-023` | `FR-ADMIN-004`, `FR-PRIV-001`, `NFR-SEC-004` | 14, 16 |
| `SC-017d` | Privacy Thresholds and Safety Floor | [Node `25-453`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=25-453) | `UC-018` | `US-024` | `FR-ADMIN-006`, `FR-PRIV-001` to `FR-PRIV-004` | 3.2, 14 |
| `SC-017e` | Admin Profile and Settings | [Node `35-300`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=35-300) | `UC-017` | `US-017` | `FR-ADMIN-001`, `FR-ADMIN-007`, `FR-PRIV-001`, `NFR-SEC-004`, `NFR-SEC-006` | 3.2, 14, 16 |

### 2.5 Detailed Screen Specifications (`SC-013` to `SC-017e`)

#### 2.5.1 Authentication (`SC-013`)

- **`SC-013` Admin Sign In (2-Step Auth):** Split desktop layout with a dark brand panel explaining team-created accounts only, `403 Forbidden` isolation and the `15`-minute idle timeout, paired with a white card for Step 1 (email and password) and Step 2 (6-digit verification code, **Proposed** TOTP method). Rejects standard `user` accounts without revealing account details. Exact additional password policy and second-step mechanism remain `TO BE DECIDED` (`FR-ADMIN-001`). Failed attempts and lockout transition to `STATE-06`.

#### 2.5.2 Core Analytics (`SC-014a` to `SC-014d`)

- **`SC-014a` Overview and Market Pulse:** Entry view after login. Includes global filter bar (`Period`, `City`, `Area`, `Category`), `4` KPI cards (Recorded Baskets, Active Users, Median Basket Spend, Area Data Coverage), Top Staple Products ranked bars (`Surf Excel 1kg`, `Dalda Cooking Oil 5L`, `Tapal Danedar 900g`, `Olpers Milk 1L Pack`, `National Salt 800g`, `Mitchells Ketchup 400g`), and a Lahore Area comparison table showing `Model Town` suppressed (`<10` users) and `Gulberg` suppressed as a secondary row to block subtraction.
- **`SC-014b` Geography (Places):** City and area view only (no GPS or street addresses). Enforces the `>= 7`-day area window guardrail with an explanation banner, displays area spend and basket volume bars (plus suppressed area rows), and compares average prices of exact matched pack sizes across `DHA`, `Bahria Town` and `Johar Town`. Notes that rare items require `>= 30` days.
- **`SC-014c` Products and Brands:** Keeps brands and pack sizes strictly separate (never merged). Shows brand share within `Laundry Detergent (1kg)` and `Cooking Oil (5L)`, repeat rate and average discount metrics, a rising/falling 30-day trend table (`Tapal Danedar 900g` `+14%` to `Imported Olive Oil 1L` `-11%`), and a suppressed rare item row (`<30d` rare rule).
- **`SC-014d` Stores:** Tracks canonical stores (`Al-Fatah`, `Imtiaz Super`, `Carrefour`, `Metro Cash`, `Jalal Sons`) with alternate spellings merged via `SC-017a`. Displays visit count (`*` rounded to `5`), growth, average basket, top category, peak 3-hour block, average discount, a suppressed niche store row, area reach bars, and a least-visited eligible store highlight card.

#### 2.5.3 Insights and Platform Health (`SC-015a` to `SC-015d`)

- **`SC-015a` Timing:** Uses **3-hour time blocks only** (no exact purchase timestamps). Displays a `7 x 8` weekday by 3-hour heat map with suppressed overnight cells (`00-03`, `03-06`) shown as muted dashes (`-`), a recording-delay distribution (`Same hour 34%`, `Same day 41%`, `Next day 15%`, `2-3 days 7%`, `4+ days 3%`), and a Seasonal Spend Pulse strip (`Ramadan Prep`, `Eid-ul-Fitr`, `School Start`, `Regular Weeks`).
- **`SC-015b` Spending and Prices:** Displays monthly Ration spend per active user, Ration share (`46%`), MoM and YoY trends, category spend bars (`Ration`, `Food`, `Utilities`, `Transport`, `Household Supplies`, `Other`), a compact 6-month total spend bar index (`Jul` to `Dec`), and a comparable-unit price-rise table (`per kg` and `per L` only) with an explicit callout that non-comparable items (`32%`) are excluded.
- **`SC-015c` Behaviour and Baskets:** Shows typical items per visit (`6.4`), median basket spend, median repeat gap (`14 days`), OCR entry share (`52%`), a frequently bought-together pair table (with minimum `>= 20` baskets support and a suppressed combo row), and the canonical `entry_method` mix (`camera_ocr`, `manual`, `upload_ocr`, `text`, `voice`, `upcoming_payment`).
- **`SC-015d` Platform Quality and Health:** Shows total expenses, active users (`DAU`/`WAU`/`MAU`), OCR scan edit rate (`18.4%`), estimated monthly API cost, six data-completeness progress bars (`Items matched`, `3h Time block`, `Brand identified`, `Store recorded`, `Unit / Pack size`, `Area recorded`), an external service health and cost table (`Receipt OCR`, `Voice Transcription`, `AI Parse & Chat`, **Proposed** `Email Reset`), and the daily `04:00 PKT` aggregation pipeline status strip (`24h` deletion propagation check).

#### 2.5.4 Custom Explorer and Export (`SC-016`)

- **`SC-016` Custom Explorer and Export:** Left panel holds saved filter sets and the Audit Log reminder; right builder exposes only approved fixed choices (`Measure`, `Group by`, `Compare`, `Category`, `Area`, `Date range`) with zero free SQL allowed. Displays the 4-element ranked result table with suppressed rows and **Must Have** `Export CSV` and `Export PDF` buttons that pass through the identical privacy checkpoint service so hidden cells stay hidden in downloaded files (`FR-ANLY-009`).

#### 2.5.5 Governance, Privacy Controls and Settings (`SC-017a` to `SC-017e`)

- **`SC-017a` Shared Catalogues and Aliases:** Tab bar covers all `7` shared lists (`Categories (10)`, `Account Templates`, `Brands`, `Product Types`, `Products`, `Stores (18)`, `Areas (12)`). Displays canonical store names with alternate spellings, search and `+ Add Store`, a reference list of the `10` default categories, and a `TO BE DECIDED` governance notice regarding deletion of catalogue entries already linked to historical expenses.
- **`SC-017b` Account Status and Support:** Enforces exact email lookup only (no user browsing). Shows only `Account Status`, `Join Month` (month precision only) and `City Summary` count, alongside a locked red `403 Forbidden` strip confirming zero access to personal spending records, receipts, budgets or internal User IDs. Includes `Suspend Account` (opens confirmation pattern in `STATE-09`), `Reactivate Account` (disabled while active), and `Send Password Reset` (**Proposed** external email service).
- **`SC-017c` Immutable Audit Log:** Read-only, append-only record showing `Timestamp (PKT)`, `Admin`, `Action`, `Target Summary` and `Filter / Rule Snapshot` in `JetBrains Mono`. Contains zero edit or delete controls, supports filtering and read-only CSV export, and states explicitly that passwords, API keys, raw OCR text and private spending amounts are never logged.
- **`SC-017d` Privacy Thresholds and Safety Floor:** Dedicated governance screen holding `FR-ADMIN-006` / `US-024` (moved out of `SC-014` per `DEC-008`). Provides **raise-only** steppers for `Minimum Distinct Users` (default `10`, hard floor `>= 5`), `Minimum Purchases` (default `20`), `Area Report Window` (`>= 7d` locked) and `Rare Product / Brand Area Window` (`>= 30d` locked), plus a permanently locked `ALWAYS ON` privacy toggle and an automatic-protections checklist.
- **`SC-017e` Admin Profile and Settings:** Opened from the top-right `SM Admin` profile cluster on every authenticated screen. Displays Admin identity, role scope, **Proposed** 2FA status, locked `15`-minute idle session countdown, **`Sign Out Now`** (returns to `SC-013`), browser display defaults (`Default City`, `Default Period`, locked `PKR / Rs.`, `Table Density`), read-only environment metadata, and the **10-tile System Edge States QA Switcher** linking straight to `STATE-01` through `STATE-10`.

### 2.6 System, Error, Empty, Loading and Edge-Case Screens (`STATE-01` to `STATE-10`)

Table 5 documents all **10 edge-case and system state screens** designed on page `02 Admin Dashboard (1440px)` and reachable directly from `SC-017e`.

**Table 5: Admin Dashboard System and Edge-Case Screen Inventory (10 Screens)**

| Code | Screen | Figma Link | Trigger Condition | Expected UI Behaviour | Recovery Path | Linked Requirements |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `STATE-01` | Narrow Filter and `<7d` Area Blocked | [Node `26-234`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=26-234) | Area window `< 7` days or narrow filter `< 10u / 20p` in `SC-016` | Blocks query, lists triggered rules, disables `CSV`/`PDF` exports, shows zero partial figures | `Widen to 30 Days & All Lahore Areas` -> `SC-016` | `FR-ANLY-008`, `FR-ANLY-009`, `FR-PRIV-002`, `FR-PRIV-003` |
| `STATE-02` | Privacy Service Offline (Fail-Closed) | [Node `26-417`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=26-417) | Privacy verification service unreachable (`HTTP 503`) | Shows red `Privacy check: OFFLINE` pill, pauses all charts and exports, leaks `0` unverified rows | `Retry Privacy Check` / `Back to Overview` -> `SC-014a` | `FR-ANLY-009`, `FR-PRIV-002` |
| `STATE-03` | `403 Forbidden` and `15m` Idle Timeout | [Node `27-268`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=27-268) | Admin idle for `15` min or attempts personal-data API | Shows `403` backend wall strip and elevated modal over dimmed screen | `Return to Admin Sign In` -> `SC-013` | `FR-ADMIN-001`, `FR-PRIV-001`, `NFR-SEC-006` |
| `STATE-04` | Account Not Found and Empty Audit Log | [Node `27-456`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=27-456) | No email match (`SC-017b`) or no filtered log rows (`SC-017c`) | Calm empty state explaining exact-match lookup only / intact read-only logs | `Clear Lookup` -> `SC-017b`; `Reset Filters` -> `SC-017c` | `FR-ADMIN-003`, `FR-ADMIN-004` |
| `STATE-05` | `404` Page Not Found (`/admin/*`) | [Node `35-555`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=35-555) | Unrecognised Admin route | Shows `HTTP 404`, attempted path and separation note for User app routes | `Return to Overview`, `Open Custom Explorer`, `Admin Settings` | `FR-PRIV-001` |
| `STATE-06` | Auth Failure, Invalid 2FA and Lockout | [Node `36-344`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=36-344) | `5` consecutive failed sign-in or 2FA attempts on `SC-013` | Locks sign-in button with `14:32` countdown, flags inputs, logs event to `SC-017c` | `Back to Normal Sign In` -> `SC-013` | `FR-ADMIN-001`, `NFR-SEC-006` |
| `STATE-07` | Query Rate Limit Exceeded (`HTTP 429`) | [Node `36-418`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=36-418) | Rapid repeated queries (`> 30` queries / `5` min) | Pauses queries with `00:45` cooldown to stop differencing probes; logs event | `Return to Overview` -> `SC-014a`; `View Audit Log` -> `SC-017c` | `FR-ANLY-008`, `FR-PRIV-003`, `NFR-SEC-006` |
| `STATE-08` | Loading Skeletons and Delayed Refresh | [Node `37-366`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=37-366) | Daily `04:00 PKT` pre-aggregation job still running | Displays KPI/chart skeleton placeholders and amber delay banner (no unverified figures) | `View Loaded Overview` -> `SC-014a` | `NFR-PERF-003` |
| `STATE-09` | Confirmation Modal and Success Toasts | [Node `37-580`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=37-580) | Suspending account (`SC-017b`) or completing export/edit/raise | Requires reason dropdown and impact checklist before suspend; shows `4` success toast patterns | `Cancel` -> `SC-017b` | `FR-ADMIN-002`, `FR-ADMIN-003`, `FR-ADMIN-006`, `FR-ANLY-009` |
| `STATE-10` | Desktop-Only Viewport Guard (`<1024px`) | [Node `37-770`](https://www.figma.com/design/r1JJ9FwNdLEgDEyIASHW4M?node-id=37-770) | Opening `/admin` on a phone or narrow browser (`390px` preview) | Explains desktop requirement for legible analytics/tables and points Users to Android app | `Return to Admin Sign In` -> `SC-013`; `Continue in Desktop Preview` -> `SC-014a` | `FR-PRIV-001` |

### 2.7 Interactive Prototype Flows

The clickable Figma prototype connects all `25` frames using `DISSOLVE` (`0.15s`, `EASE_OUT`) transitions with `329` wired interactions:

- **Sign-in flow:** `SC-013` -> **`Sign in to Admin Dashboard`** -> `SC-014a`.
- **Left-rail navigation:** All `13` navigation items (`Overview`, `Geography`, `Products & Brands`, `Stores`, `Timing`, `Spending & Prices`, `Behaviour & Baskets`, `Platform Quality`, `Custom Explorer`, `Catalogues`, `Account Status`, `Audit Log`, `Privacy Limits`) switch seamlessly between all authenticated views and shell states.
- **Privacy wall shortcut:** Clicking the bottom-left `Privacy wall: ON` badge on any authenticated screen opens `SC-017d` (`Privacy Limits`).
- **Account and Settings shortcut:** Clicking the top-right `SM Admin` profile cluster on all `20` authenticated and shell state screens opens `SC-017e` (`Admin Profile & Settings`), where **`Sign Out Now`** returns to `SC-013`.
- **QA State Switcher:** Clicking any of the `10` tiles (`STATE-01` to `STATE-10`) inside `SC-017e` jumps straight to that system or edge-case screen, and each state screen includes working recovery buttons back to normal flows.
