# DailyKhata: Screens and Navigation

| Field | Details |
| :--- | :--- |
| **Version** | 0.1 |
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

## 2. Admin Dashboard Wireframes (Desktop)

This section specifies the **five desktop screens** (`SC-013` to `SC-017`) for the separate **Admin Dashboard** website (`/admin/*`). They satisfy [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) Sections 3.2, 13, 14 and 16.

**Figma prototype status:** `TO BE DECIDED: Add shared Figma link and exported Figma screen images once Zainab and Saad finalise the shared Figma prototype.`

### 2.1 Navigation Flow and Architecture

The Mermaid flowchart below shows how an **Admin** authenticates through the two-step login screen (`SC-013`), enters the shared desktop shell containing analytics, reporting and operations screens (`SC-014` to `SC-017`), and accesses only anonymous statistics passed through the single privacy checkpoint service while every action is appended to the uneditable Audit Log.

```mermaid
flowchart LR
    Login["SC-013: Admin Login\n(2-Step Auth + 15m Timeout)"] --> Shell["Admin Desktop Shell\n(Synthetic Demo Mode Banner)"]
    Shell --> S14["SC-014: Overview, Geography,\nProducts & Brands, Stores"]
    Shell --> S15["SC-015: Timing, Spending & Prices,\nBehaviour & Baskets, Platform Quality"]
    Shell --> S16["SC-016: Custom Explorer\n& CSV/PDF Export"]
    Shell --> S17["SC-017: Catalogues,\nAccount Status & Audit Log"]
    S14 --> Privacy["Single Privacy Checkpoint\n(k>=10 users, >=20 purchases)"]
    S15 --> Privacy
    S16 --> Privacy
    S14 --> Audit["Append-Only Audit Log"]
    S15 --> Audit
    S16 --> Audit
    S17 --> Audit
```

**Figure 1: Admin Dashboard Desktop Navigation and Privacy Boundary**

**Hard separation guarantee:** No Admin screen or API can access an individual User's expenses, receipts, photos, notes, budgets, upcoming bills or chats. Requests from Admin logins to personal User endpoints return `403 Forbidden` (`FR-PRIV-001`).

### 2.2 Mandatory 4-Element Chart Card Standard (`FR-ANLY-007`)

Every chart and table on `SC-014`, `SC-015` and `SC-016` uses the following card layout required by Section 13.4 of [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md):

```text
+------------------------------------------------------------------------------+
| [Chart / Table Title]                       [Chart Type: Ranked Bar / Trend] |
| 1. Summary: Top grocery products in Bahria Town over the last 90 days.       |
| 2. Filters & Period: Category = Ration | Area = Bahria Town | Last 90 days   |
| 3. Coverage: Based on 64% of receipts that recorded an area.                 |
+------------------------------------------------------------------------------+
|                                                                              |
|   [Visualisation: Ranked bars / Trend line / Heat map / Comparison table]    |
|                                                                              |
|   Row hidden example: "Hidden for privacy (<10 users or <20 purchases)"      |
|   (Never displayed as 0)                                                     |
+------------------------------------------------------------------------------+
| 4. Privacy Note: 2 cells suppressed (including 1 secondary row) to prevent   |
|    identification by subtraction. Counts rounded to the nearest 5.           |
+------------------------------------------------------------------------------+
```

When the dashboard displays generated test data, a persistent top banner displays **Synthetic Demo Mode** (`FR-ADMIN-007`).

---

### 2.3 `SC-013`: Admin Log In with Two-Step Login

- **Linked Use Case:** `UC-017`
- **Linked User Story:** `US-017`
- **Linked Requirements:** `FR-ADMIN-001`, `FR-PRIV-001`, `NFR-SEC-006`
- **`APP_OVERVIEW.md` Section:** 3.2, 14

**Layout (Wireframe):**

```text
+------------------------------------------------------------------------------+
|  DailyKhata  |  Admin Dashboard (Desktop)                                    |
+------------------------------------------------------------------------------+
|                                                                              |
|                 +------------------------------------------+                 |
|                 |       Administrator Sign In              |                 |
|                 |  Team-created accounts only.             |                 |
|                 |  No public registration is available.    |                 |
|                 |                                          |                 |
|                 |  Step 1 of 2: Credentials                |                 |
|                 |  Email:    [ admin@example.org        ]  |                 |
|                 |  Password: [ ******************       ]  |                 |
|                 |                                          |                 |
|                 |  Step 2 of 2: Verification Code          |                 |
|                 |  Code:     [ 123 456                  ]  |                 |
|                 |                                          |                 |
|                 |             [ Sign In ]                  |                 |
|                 |                                          |                 |
|                 |  Idle timeout: 15 minutes.               |                 |
|                 |  All logins are recorded in Audit Log.   |                 |
|                 +------------------------------------------+                 |
|                                                                              |
+------------------------------------------------------------------------------+
```

**Notes and states:**
- Rejects standard `user` accounts and invalid two-step codes without leaking details.
- Exact Admin password policy and second-step mechanism are `TO BE DECIDED` (`FR-ADMIN-001`).
- Displays a session-expired notice after 15 minutes of inactivity.

---

### 2.4 `SC-014`: Overview, Geography, Products and Brands, Stores

- **Linked Use Case:** `UC-018`
- **Linked User Stories:** `US-018`, `US-024`
- **Linked Requirements:** `FR-ANLY-001`, `FR-ANLY-002`, `FR-ANLY-003`, `FR-ANLY-007`, `FR-ADMIN-006`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003`
- **`APP_OVERVIEW.md` Section:** 13.1, 13.2 (A, B, C), 13.4, 14

**Layout (Wireframe):**

```text
+------------------------------------------------------------------------------+
| DailyKhata Admin | [SYNTHETIC DEMO MODE] | Privacy: >=10u/>=20p | Log out    |
+------------------+-----------------------------------------------------------+
| Navigation       | Tabs: [Overview] [Geography] [Products & Brands] [Stores] |
| > SC-014 Core    | Global Filters: [Period: Last 30d v] [City: All v]        |
|   SC-015 Habits  |                 [Area: All v] [Refresh: Daily]            |
|   SC-016 Explore |-----------------------------------------------------------|
|   SC-017 Manage  | [Card: Total Baskets*] [Active Users*] [Top Area] [Avg]   |
|                  |-----------------------------------------------------------|
| Privacy Threshold| +-------------------------+ +---------------------------+ |
| Control (Raise   | | Ranked Bars: Top Stores | | Comparison Table: Places  | |
| Only; Floor >=5) | | Summary + Filters + Cov | | DHA vs Bahria Town        | |
| [Min Users: 10 ] | | Privacy Note            | | (Area window >= 7 days)   | |
| [Min Purch: 20 ] | +-------------------------+ +---------------------------+ |
|                  | +-------------------------------------------------------+ |
|                  | | Trend Line & Brand Share (Distinct Brands/Pack Sizes) | |
|                  | | Rare product/brand by area requires >= 30 days        | |
|                  | | Suppressed cells: "Hidden for privacy" (never 0)      | |
|                  | +-------------------------------------------------------+ |
+------------------------------------------------------------------------------+
* Counts rounded to the nearest 5.
```

**Notes and states:**
- Covers **Overview**, **Geography** (Section 13.2 A), **Products and Brands** (Section 13.2 B) and **Stores** (Section 13.2 C).
- Includes the Admin privacy threshold control (`FR-ADMIN-006`, `US-024`): Admins may raise thresholds only; minimum user limit cannot go below `5`, and privacy protection cannot be disabled.
- Never merges distinct brands or pack sizes. Shows pre-aggregated summaries refreshed at least once per day (`NFR-PERF-003`).

---

### 2.5 `SC-015`: Timing, Spending and Prices, Behaviour and Baskets, Platform Quality

- **Linked Use Case:** `UC-018`
- **Linked User Story:** `US-018`
- **Linked Requirements:** `FR-ADMIN-005`, `FR-ANLY-004`, `FR-ANLY-005`, `FR-ANLY-006`, `FR-ANLY-007`, `FR-PRIV-001` to `FR-PRIV-004`
- **`APP_OVERVIEW.md` Section:** 13.1, 13.2 (D, E, F, G), 13.4, 14

**Layout (Wireframe):**

```text
+------------------------------------------------------------------------------+
| DailyKhata Admin | [SYNTHETIC DEMO MODE] | Privacy: >=10u/>=20p | Log out    |
+------------------+-----------------------------------------------------------+
| Navigation       | Tabs: [Timing] [Spending & Prices]                        |
|   SC-014 Core    |       [Behaviour & Baskets] [Platform Quality]            |
| > SC-015 Habits  | Filters: [Period: Last 90d v] [City/Area v] [Category v]  |
|   SC-016 Explore |-----------------------------------------------------------|
|   SC-017 Manage  | +-------------------------+ +---------------------------+ |
|                  | | Heat Map: Weekday x     | | Ranked Bars: Recording    | |
|                  | | 3-Hour Block (no exact  | | Delay (Same hr, Same day, | |
|                  | | purchase timestamps)    | | Next day, 2-3d, 4+d)      | |
|                  | | Summary+Filt+Cov+Note   | | Summary+Filt+Cov+Note     | |
|                  | +-------------------------+ +---------------------------+ |
|                  | +-------------------------+ +---------------------------+ |
|                  | | Pair Table: Frequently  | | Progress Bars: Data       | |
|                  | | Bought Together         | | Completeness (items,      | |
|                  | | (Aggregate shares only) | | store, area, time, brand, | |
|                  | | Summary+Filt+Cov+Note   | | unit) & Scan Edits        | |
|                  | +-------------------------+ +---------------------------+ |
|                  | [Platform Health Strip: Uptime | Errors | Latency | API $]|
+------------------------------------------------------------------------------+
```

**Notes and states:**
- Covers **Timing** (Section 13.2 D: 3-hour blocks, seasonal peaks such as Ramadan, Eid and school start, recording delay), **Spending and Prices** (Section 13.2 E: category shares, monthly Ration spend, comparable-unit price rises), **Behaviour and Baskets** (Section 13.2 F: bought-together pairs, repeat intervals, entry method mix), and **Platform Quality** (Section 13.2 G: completeness, OCR edit rates, uptime, errors, response time, OCR/voice/AI API costs).
- Expenses without a purchase time are never given a guessed time. Products without comparable units are excluded from price-rise charts.

---

### 2.6 `SC-016`: Custom Explorer and Export

- **Linked Use Cases:** `UC-019`, `UC-020`
- **Linked User Stories:** `US-019`, `US-020`
- **Linked Requirements:** `FR-ANLY-007`, `FR-ANLY-008`, `FR-ANLY-009`, `FR-PRIV-002` to `FR-PRIV-004`
- **`APP_OVERVIEW.md` Section:** 13.3, 13.4, 14

**Layout (Wireframe):**

```text
+------------------------------------------------------------------------------+
| DailyKhata Admin | [SYNTHETIC DEMO MODE] | Privacy: >=10u/>=20p | Log out    |
+------------------+-----------------------------------------------------------+
| Navigation       | Custom Explorer (Fixed Safe Choices - No Free SQL)        |
|   SC-014 Core    |-----------------------------------------------------------|
|   SC-015 Habits  | Measure:  [Purchase count v]    Group by: [Product v]     |
| > SC-016 Explore | Compare:  [None / Area / Period / Store / Brand v]        |
|   SC-017 Manage  | Filters:  [Dates: Last 90d] [Category: Ration]            |
|                  |           [Area: Bahria Town] [Store: All] [Entry: All]   |
| Saved Filter Sets| [Run Report]  [Save Filter Set]  [Export CSV] [Export PDF]|
| - Top 5 Bahria   |-----------------------------------------------------------|
| - Q4 Ration      | 1. Summary: Top 5 Ration products in Bahria Town (90d).   |
|                  | 2. Filters: Ration | Bahria Town | Last 90 days           |
|                  | 3. Coverage: 71% of receipts had an area and clean brand. |
|                  | +-------------------------------------------------------+ |
|                  | | Ranked Table (example)          | Count*   | Status   | |
|                  | | Item A                          | 45       | Shown    | |
|                  | | Item B                          | Hidden   | Privacy  | |
|                  | | Item C (secondary suppression)  | Hidden   | Privacy  | |
|                  | +-------------------------------------------------------+ |
|                  | 4. Privacy Note: Same rules apply to CSV/PDF exports.     |
+------------------------------------------------------------------------------+
* Rounded to the nearest 5.
```

**Notes and states:**
- Offers **only** the fixed Measures, Group-by options, Filters and Comparisons from Section 13.3 of `guide/APP_OVERVIEW.md`. No free-text database queries exist.
- Export buttons (`CSV` and `PDF`, **Must Have** for Admin) run through the identical privacy checkpoint service so suppressed cells remain hidden in downloaded files (`FR-ANLY-009`).
- Every run, saved filter set and export is appended to the Audit Log.

---

### 2.7 `SC-017`: Catalogues, Account Status and Audit Log

- **Linked Use Cases:** `UC-021`, `UC-022`, `UC-023`
- **Linked User Stories:** `US-021`, `US-022`, `US-023`
- **Linked Requirements:** `FR-ADMIN-002`, `FR-ADMIN-003`, `FR-ADMIN-004`, `FR-CAT-002`, `FR-COA-001`, `FR-PRIV-001`
- **`APP_OVERVIEW.md` Section:** 3.2, 6, 13.1, 14, 15

**Layout (Wireframe):**

```text
+------------------------------------------------------------------------------+
| DailyKhata Admin | [SYNTHETIC DEMO MODE] | Privacy: >=10u/>=20p | Log out    |
+------------------+-----------------------------------------------------------+
| Navigation       | Tabs: [Catalogues] [Account Status] [Audit Log]           |
|   SC-014 Core    |-----------------------------------------------------------|
|   SC-015 Habits  | (A) Catalogues: [Categories] [Account Templates] [Brands] |
|   SC-016 Explore |                 [Product Types] [Stores] [Areas]          |
| > SC-017 Manage  |     Manage canonical names & alternate spellings.         |
|                  |     [+ Add Entry]  [Edit]  (All changes logged)           |
|                  |-----------------------------------------------------------|
|                  | (B) Account Status (Email Lookup Only - No Spending Data) |
|                  |     Search Email: [ user@example.com        ] [Find]      |
|                  |     Result: Status: Active | Join Month: 2026-10          |
|                  |             City Count Summary Only (no personal history) |
|                  |     Actions: [Suspend] [Reactivate] [Send Password Reset] |
|                  |     * Notice: Expenses, receipts, budgets, bills & chats  |
|                  |       are strictly inaccessible (403 Forbidden).          |
|                  |-----------------------------------------------------------|
|                  | (C) Audit Log (Read-Only / Uneditable)                    |
|                  |     Time | Admin | Action | Summary | Filters             |
|                  |     No Edit or Delete buttons. No secrets/amounts logged. |
+------------------------------------------------------------------------------+
```

**Notes and states:**
- **Catalogues:** Supports categories, Chart of Accounts templates, brands, product types, stores (with alternate spellings) and areas (with alternate spellings). Whether in-use entries can be deleted is `TO BE DECIDED` (`FR-ADMIN-002`, `FR-CAT-002`).
- **Account Status:** Shows only account status, join month and city counts. Never displays spending data or links to personal records. Password reset sends via the **Proposed** external Email service.
- **Audit Log:** Strictly read-only, with empty-log and load-error states.

---

### 2.8 Admin Dashboard Privacy and Error States

| Condition | Expected UI Behaviour |
| :--- | :--- |
| Group below `10` distinct users or `20` purchases (or raised threshold) | Cell displays `"Hidden for privacy"` (never `0`). Privacy note explains the suppression. |
| Secondary row could reveal a hidden row via subtraction | Both rows display `"Hidden for privacy"` with note explaining complementary suppression. |
| Area report requested with `< 7` days | Blocked before query runs with message: `"Area reports require at least 7 days."` |
| Rare product/brand report by area requested with `< 30` days | Blocked before query runs with message: `"Rare product or brand reports by area require at least 30 days."` |
| Overly narrow filter combination | Blocked with clear message advising wider filters. |
| Privacy service unavailable | Charts and `CSV`/`PDF` exports fail closed (`"Results unavailable because the privacy service is offline"`). Never displays unverified numbers. |
| Admin idle for `15` minutes | Session cleared and redirected to `SC-013`. |
| Admin calls personal User endpoint | Returns `403 Forbidden`; no personal data displayed. |
| Account Status search matches no email | Displays `"No account found for that email address."` |
| Audit Log has no records | Displays `"No administrative activity recorded yet."` |
