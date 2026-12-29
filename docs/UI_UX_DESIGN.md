# DailyKhata: Screens and Navigation

| Field | Details |
| :--- | :--- |
| **Version** | 0.5 |
| **Date** | 30 December 2026 |
| **Status** | Draft |
| **Authors** | Zainab Ali Baig (Section 1), Saad Mughal (Section 2) |

---

## 1. User App Wireframes (Android)

This section describes the Android User app for `SC-001` to `SC-012`. It covers [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) Sections 4 to 12 and 16. Nothing here is built in application code. The names, stores and amounts on the screens are made up.

- **Figma file (shared with the Admin Dashboard):** [DailyKhata](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5), page [`02 User App (Android 360px)`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=6-36)
- **Prototype start:** `SC-001a: Register`, in the flow named `DailyKhata User App`
- **Review start:** `STATES: State Switcher`, which opens each error, empty and offline state directly
- **Size:** `360px` wide, at least `800px` high. Longer screens scroll up and down only.
- **Design set:** 81 app frames (77 screens and states, and 4 checks at 150% text size), plus the State Switcher review aid

The visual style is the same **Ledger Craft** direction (**Proposed**) as the Admin Dashboard in Section 2.1. Both products use the same colours from page `01 Design System`. The app uses `Inter` with `14px` body text. Buttons and fields are at least `48px` high, and other touch targets, such as chips, text links and the Account button, are at least `44px`. The five tabs are one shared component, `BottomNav`.

### 1.1 Screen Inventory

Table 1 links each screen code to its frames, use cases and user stories.

**Table 1: User App Screen Inventory**

| Code | Screen | Frames | Linked UC(s) | Linked US(s) | `APP_OVERVIEW.md` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SC-001` | Register, privacy policy, group statistics notice and I agree | `SC-001a` to `SC-001d` | `UC-001` | `US-001` | 4.1, 4.2 |
| `SC-002` | Email verification, log in and password reset | `SC-002a` to `SC-002f`, `SC-002a2` | `UC-001`, `UC-002` | `US-001`, `US-002` | 4.1, 4.3, 16 |
| `SC-003` | Home | `SC-003a` to `SC-003d` | `UC-010` | `US-010` | 8, 9, 10 |
| `SC-004` | Manual, quick text and voice entry | `SC-004a` to `SC-004g` | `UC-005`, `UC-006`, `UC-007` | `US-005`, `US-006`, `US-007` | 5, 5.1 |
| `SC-005` | Receipt capture and loading | `SC-005a` to `SC-005e` | `UC-008` | `US-008` | 5, 5.2, 16 |
| `SC-006` | Draft review | `SC-006a` to `SC-006i` | `UC-009` | `US-009` | 5, 5.1, 5.2, 5.3, 6 |
| `SC-007` | History, search, edit and delete | `SC-007a` to `SC-007l` | `UC-010`, `UC-011` | `US-010`, `US-011` | 8 |
| `SC-008` | Product Ledger | `SC-008a` to `SC-008c` | `UC-012` | `US-012` | 7.1, 7.2, 7.3 |
| `SC-009` | Budgets and Available to spend | `SC-009a` to `SC-009d` | `UC-013` | `US-013` | 9, 10 |
| `SC-010` | Upcoming bills and Mark as paid | `SC-010a` to `SC-010i` | `UC-014`, `UC-015` | `US-014`, `US-015` | 10, 11 |
| `SC-011` | Personal Money Assistant | `SC-011a` to `SC-011g` | `UC-016` | `US-016` | 12 |
| `SC-012` | Account and account deletion | `SC-012a` to `SC-012f` | `UC-003`, `UC-004` | `US-003`, `US-004` | 4.3, 16 |

### 1.2 Navigation Flow

Figure 1 shows the main paths. Five tabs stay at the bottom of the main screens: Home, History, Add, Budgets and Assistant. The round button at the top right opens Account. Every way of adding an expense, including a paid bill, goes through a Draft first.

```mermaid
flowchart LR
    S1["SC-001: Register\nand I agree"] --> S2["SC-002: Verify\nand log in"] --> S3["SC-003: Home"]
    S3 --> S4["SC-004: Form,\nquick text, voice"]
    S4 --> S5["SC-005: Scan receipt"]
    S4 --> S6["SC-006: Draft review"]
    S5 --> S6
    S6 -->|Save| S3
    S3 --> S7["SC-007: History"] --> S8["SC-008: Product Ledger"]
    S3 --> S9["SC-009: Budgets"]
    S3 --> S10["SC-010: Upcoming bills"]
    S10 -->|Mark as paid| D["SC-010e: Draft from bill"] -->|Save| S10
    S3 --> S11["SC-011: Personal\nMoney Assistant"]
    S3 --> S12["SC-012: Account"]
    S12 -->|Log out| S2
```

**Figure 1: User App Navigation Flow**

### 1.3 Screen Notes

#### `SC-001`: Register and consent

The User enters a display name, email and password. The next screen has a privacy policy link and a separate notice about group statistics. The notice says what is used, why, what Admins never see, and that it is always on. There is no switch. No account is created until the User taps **I agree**.

![SC-001 Register and consent screens](images/user-app/sc-001.png)

**Figure 2: `SC-001` Register and Consent**

#### `SC-002`: Verify, log in and reset password

The log in error does not say whether the email or the password was wrong. After 5 wrong tries in 15 minutes the button waits before the next try. The `0:45` wait is only an example. The reset message is the same whether or not an account exists.

![SC-002 Verification, log in and reset screens](images/user-app/sc-002.png)

**Figure 3: `SC-002` Email Verification, Log In and Password Reset**

#### `SC-003`: Home

Home shows Available to spend, budget status, upcoming bills, this month's total, category totals and the number of expenses. In the example, Rs. 60,000 - Rs. 46,000 - Rs. 4,350 = Rs. 9,650. Every budget at 100% or more is shown in a red alert, and every budget from 80% is shown in an amber warning, so Home matches `SC-009a`. `SC-003b` shows the same screen after the example receipt is saved.

![SC-003 Home screens](images/user-app/sc-003.png)

**Figure 4: `SC-003` Home**

#### `SC-004`: Form, quick text and voice

The four choices at the top switch between the ways to add an expense. A zero amount and a future date each show an error beside the field. Before voice is used for the first time, the User is told that the recording goes to an outside service. The words can be edited before a Draft is made.

![SC-004 Expense entry screens](images/user-app/sc-004.png)

**Figure 5: `SC-004` Manual, Quick Text and Voice Entry**

#### `SC-005`: Scan receipt

The User takes a photo or uploads a `JPEG` or `PNG` picture of up to 10 MB. The loading screen stops at 60 seconds and offers **Try again** or **Enter by hand**.

![SC-005 Receipt capture screens](images/user-app/sc-005.png)

**Figure 6: `SC-005` Receipt Capture and Loading**

#### `SC-006`: Draft review

A **Draft, not saved** label stays at the top. Unsure values are marked, every item has its own category, and the original printed text is kept. Items and charges must equal the bill total before **Save** works. A possible duplicate gives a warning, but the User can still save. Budget alerts appear after saving and never block it.

![SC-006 Draft review screens](images/user-app/sc-006.png)

**Figure 7: `SC-006` Draft Review**

#### `SC-007`: History

Expenses are listed newest first. Filters cover dates, category (including items inside receipts), store or item words, and price. Both receipts and single expenses can be edited or deleted (`SC-007f` and `SC-007g`, `SC-007k` and `SC-007l`). Delete asks for confirmation. If the expense was changed somewhere else, the app shows both versions before saving.

![SC-007 History screens](images/user-app/sc-007.png)

**Figure 8: `SC-007` History, Search, Edit and Delete**

#### `SC-008`: Product Ledger

The Product Ledger lists past purchases with the price after discount. Different sizes are compared by price per unit and are never merged. If a size is missing, the app says so and makes no comparison.

![SC-008 Product Ledger screens](images/user-app/sc-008.png)

**Figure 9: `SC-008` Product Ledger**

#### `SC-009`: Budgets and Available to spend

Each budget shows the amount spent, amount left, percentage used and unpaid bills. The label changes at 80% and at 100%. Utilities shows why the two figures differ: 89% is spent, but unpaid bills make it **Over by Rs. 3,250**.

![SC-009 Budget screens](images/user-app/sc-009.png)

**Figure 10: `SC-009` Budgets and Available to Spend**

#### `SC-010`: Upcoming bills

Bills are grouped as overdue, this month and later. Bills due in a later month do not lower this month's Available to spend. **Mark as paid** opens a Draft. The bill stays unpaid if the Draft is thrown away.

![SC-010 Upcoming bill screens](images/user-app/sc-010.png)

**Figure 11: `SC-010` Upcoming Bills and Mark as Paid**

#### `SC-011`: Personal Money Assistant

Answers are split into **Fact**, **Calculation** and **Suggestion**. When data is missing, the assistant says so and gives no percentage. It refuses investment questions. A failed answer can be tried again.

![SC-011 Personal Money Assistant screens](images/user-app/sc-011.png)

**Figure 12: `SC-011` Personal Money Assistant**

#### `SC-012`: Account

The User can change the display name, default month, home city and area, and password. Deleting the account shows what happens at once, within 24 hours and within 30 days.

![SC-012 Account screens](images/user-app/sc-012.png)

**Figure 13: `SC-012` Account and Account Deletion**

### 1.4 Required States

Table 2 shows where each state required by the team plan can be seen.

**Table 2: Required States**

| State | Frame(s) |
| :--- | :--- |
| Empty history | `SC-007d`, `SC-003c` |
| Field errors (zero amount, future date) | `SC-004b`, also `SC-001b` and `SC-010g` |
| Scanning, then failed at 60 seconds with retry or manual entry | `SC-005c`, `SC-005d` |
| Possible duplicate | `SC-006e` |
| Edit conflict | `SC-007h` |
| Budget warning at 80% | `SC-003a`, `SC-003b`, `SC-006i`, `SC-009a` |
| Budget alert at 100%, saving not blocked | `SC-003a`, `SC-003b`, `SC-006h`, `SC-006i`, `SC-009c`, `SC-010h` |
| Over by Rs. X | `SC-009a`, `SC-009c` |
| Bad internet or failed service | `SC-003d`, `SC-006f`, `SC-004g`, `SC-011e` |

### 1.5 Readability at 150% Text Size

Four busy screens were redrawn with text at 150%: consent, Home, form errors and receipt Draft. A layout check in a desktop browser on 28 December 2026 found nothing wider than the `360px` frame. Home changed on 29 December 2026, and a layout check of all four frames in Figma again found nothing outside the frame. The other screens have not been checked at this size, and no Android phone has been used. To fit five tabs, the tab labels grow to 118% only. Clock and logo text do not grow.

![Four screens at 150% text size](images/user-app/text-150.png)

**Figure 14: Screens at 150% Text Size**

### 1.6 Open Questions

Table 3 lists open questions where the prototype shows one possible answer so the flow can be clicked. The team still needs to decide.

**Table 3: User App Open Questions**

| Question | Shown in the prototype |
| :--- | :--- |
| TO BE DECIDED: which category do tax and service charges count in? | A separate "Tax and charges" line on Home (`SC-003b`) |
| TO BE DECIDED: how does the User confirm account deletion? (`FR-AUTH-008`) | Entering the password (`SC-012d`, **Proposed**) |
| TO BE DECIDED: what is shown when no budget is set? (`FR-BUD-004`) | A prompt to set a budget (`SC-003c`) |
| TO BE DECIDED: what happens if the User does not accept an outside service notice? (`FR-PRIV-006`) | The User can type instead, or leave the assistant (`SC-004d`, `SC-005b`, `SC-011a`) |
| TO BE DECIDED: after an edit conflict, may the User save over the newer version? | Yes, after a warning (`SC-007h`) |
| TO BE DECIDED: how long is the wait after 5 wrong log in tries? | An example of 45 seconds (`SC-002c`) |

---

## 2. Admin Dashboard Design and Figma Prototype (Desktop)

This section specifies the **15 core desktop screens** (`SC-013` to `SC-017e`) and **10 system and edge-case screens** (`STATE-01` to `STATE-10`) for the separate **Admin Dashboard** website (`/admin/*`). They satisfy [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) Sections 3.2, 13, 14, 15, 16 and 20.

Nothing described in this section is built in application code yet. All layouts below document the interactive Figma prototype for team and supervisor review. It was first created on branch `docs/ui-ux-redesign` and now sits in the same Figma file as the User app (`DEC-009`).

- **Figma File (shared with the User app):** [DailyKhata](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5)
- **Design System Page:** [`01 Design System`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=6-35)
- **Prototype Page:** [`03 Admin Dashboard (1440px)`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=20-2)
- **Prototype Start Node:** [`SC-013`: Admin Sign In](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-153) (Flow: `DailyKhata Admin Dashboard`, `25` screens, `511` total links including `329` on screen frames and `182` inside `AdminSidebar`, `DISSOLVE 0.15s EASE_OUT`)
- **Scope Boundary:** The Android User app (`SC-001` to `SC-012`) is designed by Zainab Ali Baig on its own page of the same Figma file and is described in Section 1.

### 2.1 Visual Design Direction and Design System (`Ledger Craft`, **Proposed**)

The **Ledger Craft** visual direction (**Proposed**, pending formal team and supervisor sign-off) avoids generic gradients and heavy shadows in favour of flat hairline borders, warm paper contrast, a grounded dark slate navigation rail, and tabular monospace figures inspired by real accounting ledgers.

Table 4 lists the core semantic colour tokens configured in the Figma `Semantic` variable collection (`01 Design System`).

**Table 4: Core Colour Tokens (Shared by Both Products, Proposed)**

| Token | Value | Usage |
| :--- | :--- | :--- |
| `bg/canvas` | `#F8F7F4` | Main page background behind cards |
| `bg/surface` | `#FFFFFF` | Cards, tables, top bar, modals and inputs |
| `bg/sunken` | `#F1EFEA` | Table headers, secondary pills, footer strip, loading skeletons and suppressed heat map cells |
| `bg/rail` | `#141918` | Persistent `240px` left navigation rail |
| `bg/rail-active` | `#1E2624` | Active left-rail navigation row background |
| `bg/brand` | `#0F5C4A` | Primary actions, brand mark, circular Admin avatar and peak heat map cells |
| `bg/brand-subtle` | `#E8F2EE` | Active tabs, policy callouts, healthy badges and success messages |
| `bg/warning-subtle` | `#FDF3E3` | **Synthetic Demo Mode** badge, guardrail blocks and delayed refresh warnings |
| `bg/danger-subtle` | `#FCEBEB` | `403 Forbidden`, `HTTP 503` offline, auth lockout and destructive notices |
| `bg/info-subtle` | `#EEF2F6` | Locked controls and `"Hidden for privacy"` pills (never shown as `0`) |
| `border/default` | `#E6E3DC` | Standard `1px` hairline card and table divider border |
| `text/primary` | `#171A19` | Headings, KPI figures and primary table values |
| `text/secondary` | `#525A57` | Card summaries, descriptions and secondary labels |
| `text/muted` | `#626A66` | Captions, metadata, coverage lines and footer notices. At least `4.5:1` contrast on the light backgrounds above |
| `chart/heat-1` to `chart/heat-4` | `#DCEBE6`, `#A7D0C4`, `#69AF9B`, `#1B7B66` | Low to high steps of the `SC-015a` heat map |

Table 5 summarises the typography styles, layout spacing, corner radii and reusable Figma components shared across all `25` screens.

**Table 5: Typography, Layout Rules and Reusable Components**

| Category | Specification | Notes |
| :--- | :--- | :--- |
| UI Font | `Inter` (`Regular`, `Medium`, `Semi Bold`, `Bold`) | Headings, navigation, forms, badges and prose |
| Numeric / Code Font | `JetBrains Mono` (`Regular`, `Medium`, `Bold`) | Timestamps, route paths, counts, prices, filters and audit snapshots |
| Spacing Scale | `4`, `8`, `12`, `16`, `20`, `24`, `32` px | Set directly on frames. The shared file has no spacing variables yet |
| Corner Radius | `6`, `8`, `10`, `24`, `9999` px | Flat cards (`8px`), buttons/inputs (`6px`), Admin avatar (`28x28`, `9999px`) |
| Reusable Components | `Button / Desktop`, `Badge / Desktop`, `FormField / Desktop`, `KPICard / Desktop`, `AdminSidebar` | The first four are on `01 Design System`. `AdminSidebar` is above the screens on `03 Admin Dashboard (1440px)`, because its links must stay on the same page as the screens |
| Desktop Shell Grid | `1440 x 900` px (`240px` rail + `1200px` main column) | Minimum supported width `1024px`; narrower screens display `STATE-10` |

### 2.2 Navigation Flow and Privacy Boundary

Figure 15 shows how an **Admin** authenticates through the two-step sign-in screen (`SC-013`), enters the persistent desktop shell (`13` left-rail views plus the top-right `SM Admin` profile cluster), switches to account settings or any edge-case screen (`SC-017e` and `STATE-01` to `STATE-10`), and reads only pre-aggregated anonymous summaries verified by the single privacy checkpoint while every action is written to the immutable Audit Log.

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

**Figure 15: Admin Dashboard Desktop Navigation, Settings and Privacy Boundary**

**Hard separation guarantee:** No Admin screen or API can read an individual User's expenses, receipts, photos, notes, budgets, upcoming bills or chats. Requests from Admin logins to personal User endpoints return `403 Forbidden` (`FR-PRIV-001`). The Admin Dashboard reads isolated, daily pre-aggregated anonymous summary tables using a separate read-only database account.

### 2.3 Mandatory 4-Element Chart Card Standard (`FR-ANLY-007`)

Every chart and table on `SC-014a` to `SC-014d`, `SC-015a` to `SC-015d` and `SC-016` includes the four mandatory elements defined in Section 13.4 of [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md), summarised in Table 6.

**Table 6: Mandatory Elements on Every Admin Chart and Table Card**

| # | Element | Purpose | Example from Prototype |
| :--- | :--- | :--- | :--- |
| 1 | Plain English Summary | States the main takeaway in one short sentence | `"DHA averages Rs. 3,420 per basket, 29% higher than Johar Town (Rs. 2,650)."` |
| 2 | Active Filters and Time Period | Shows exact scope behind the figures | `"Filters: Area window >= 7d · Last 30 days"` |
| 3 | Data Coverage Percentage | Shows what share of records carried the required field | `"Coverage: 64% of receipts recorded an area"` |
| 4 | Privacy and Rounding Note | Explains suppressed cells and rounding (`*` = nearest 5) | `"Hidden cells never show as 0. Model Town (<10 users) & Gulberg (secondary) suppressed."` |

Whenever generated sample data is shown (Lahore areas DHA Lahore, Bahria Town and Johar Town), the top bar displays the persistent amber **`SYNTHETIC DEMO MODE`** badge (`FR-ADMIN-007`), alongside `Refreshed daily · 04:00 PKT`, the active threshold pill (`k >= 10u / >= 20p`), and the circular `28x28` `SM Admin` profile button.

### 2.4 Admin Dashboard Core Screen Inventory (`SC-013` to `SC-017e`)

Table 7 maps all **15 core desktop screens** in the Figma prototype to their deep links, Use Cases, User Stories, requirements and source sections in `guide/APP_OVERVIEW.md`.

**Table 7: Admin Dashboard Core Screen Inventory (15 Screens)**

| Code | Screen | Figma Link | Linked UC(s) | Linked US(s) | Linked Requirements | `APP_OVERVIEW.md` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SC-013` | Admin Sign In (2-Step Auth) | [Node `21-153`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-153) | `UC-017` | `US-017` | `FR-ADMIN-001`, `FR-PRIV-001`, `NFR-SEC-004`, `NFR-SEC-006` | 3.2, 14 |
| `SC-014a` | Overview and Market Pulse | [Node `21-212`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-212) | `UC-018` | `US-018` | `FR-ANLY-001`, `FR-ANLY-002`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.1, 13.2, 13.4, 20 |
| `SC-014b` | Geography (Places) | [Node `21-678`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-678) | `UC-018` | `US-018` | `FR-ANLY-001`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 A, 13.4, 14 |
| `SC-014c` | Products and Brands | [Node `21-975`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-975) | `UC-018` | `US-018` | `FR-ANLY-002`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 B, 13.4, 14 |
| `SC-014d` | Stores | [Node `21-1306`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-1306) | `UC-018` | `US-018` | `FR-ANLY-003`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 C, 13.4, 14 |
| `SC-015a` | Timing | [Node `21-1628`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-1628) | `UC-018` | `US-018` | `FR-ANLY-004`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 D, 13.4 |
| `SC-015b` | Spending and Prices | [Node `21-2031`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-2031) | `UC-018` | `US-018` | `FR-ANLY-005`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 E, 13.4 |
| `SC-015c` | Behaviour and Baskets | [Node `21-2344`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-2344) | `UC-018` | `US-018` | `FR-ANLY-006`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004`, `NFR-PERF-003` | 13.2 F, 13.4 |
| `SC-015d` | Platform Quality and Health | [Node `21-2621`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-2621) | `UC-018` | `US-018` | `FR-ADMIN-005`, `FR-ANLY-007`, `FR-ADMIN-007`, `FR-PRIV-001`, `NFR-PERF-003` | 13.2 G, 16 |
| `SC-016` | Custom Explorer and Export | [Node `21-455`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-455) | `UC-019`, `UC-020` | `US-019`, `US-020` | `FR-ANLY-007`, `FR-ANLY-008`, `FR-ANLY-009`, `FR-ADMIN-007`, `FR-PRIV-001` to `FR-PRIV-004` | 13.3, 13.4, 14 |
| `SC-017a` | Shared Catalogues and Aliases | [Node `21-2915`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-2915) | `UC-021` | `US-021` | `FR-ADMIN-002`, `FR-CAT-002`, `FR-COA-001`, `FR-PRIV-001` | 3.2, 6, 15 |
| `SC-017b` | Account Status and Support | [Node `21-3172`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-3172) | `UC-022` | `US-022` | `FR-ADMIN-003`, `FR-PRIV-001` | 3.2, 14 |
| `SC-017c` | Immutable Audit Log | [Node `21-3338`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-3338) | `UC-023` | `US-023` | `FR-ADMIN-004`, `FR-PRIV-001`, `NFR-SEC-004` | 14, 16 |
| `SC-017d` | Privacy Thresholds and Safety Floor | [Node `21-3577`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-3577) | `UC-018` | `US-024` | `FR-ADMIN-006`, `FR-PRIV-001` to `FR-PRIV-004` | 3.2, 14 |
| `SC-017e` | Admin Profile and Settings | [Node `21-4445`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4445) | `UC-017` | `US-017` | `FR-ADMIN-001`, `FR-ADMIN-007`, `FR-PRIV-001`, `NFR-SEC-004`, `NFR-SEC-006` | 3.2, 14, 16 |

### 2.5 Detailed Screen Specifications (`SC-013` to `SC-017e`)

#### 2.5.1 Authentication (`SC-013`)

- **`SC-013` Admin Sign In (2-Step Auth):** Split desktop layout with a dark brand panel explaining team-created accounts only, `403 Forbidden` isolation and the `15`-minute idle timeout, paired with a white card for Step 1 (email and password) and Step 2 (6-digit verification code, **Proposed** TOTP method). Rejects standard `user` accounts without revealing account details. Exact additional password policy and second-step mechanism remain `TO BE DECIDED` (`FR-ADMIN-001`). Failed attempts and lockout transition to `STATE-06`.

#### 2.5.2 Core Analytics (`SC-014a` to `SC-014d`)

- **`SC-014a` Overview and Market Pulse:** Entry view after login. Includes global filter bar (`Period`, `City`, `Area`, `Category`), `4` KPI cards (Recorded Baskets, Active Users, Median Basket Spend, Area Data Coverage), Top Staple Products ranked bars (`Surf Excel 1kg`, `Dalda Cooking Oil 5L`, `Tapal Danedar 900g`, `Olpers Milk 1L`, `National Salt 800g`, `Mitchells Ketchup 400g`), and a Lahore Area comparison table showing `Model Town` suppressed (`<10` users) and `Gulberg` suppressed as a secondary row to block subtraction.
- **`SC-014b` Geography (Places):** City and area view only (no GPS or street addresses). Enforces the `>= 7`-day area window guardrail with an explanation banner, displays area spend and basket volume bars (plus suppressed area rows), and compares average prices of exact matched pack sizes across `DHA`, `Bahria Town` and `Johar Town`. Notes that rare items require `>= 30` days.
- **`SC-014c` Products and Brands:** Keeps brands and pack sizes strictly separate (never merged). Shows brand share within `Laundry Detergent (1kg)` and `Cooking Oil (5L)`, repeat rate and average discount metrics, a rising/falling 30-day trend table (`Tapal Danedar 900g` `+14%` to `Imported Olive Oil 1L` `-11%`), and a suppressed rare item row (`<30d` rare rule).
- **`SC-014d` Stores:** Tracks canonical stores (`Al-Fatah`, `Imtiaz Super`, `Carrefour`, `Metro Cash`, `Jalal Sons`) with alternate spellings merged via `SC-017a`. Displays visit count (`*` rounded to `5`), growth, average basket, top category, peak 3-hour block, average discount, a suppressed niche store row, area reach bars (areas hidden on `SC-014b`, such as `Gulberg`, are never named here), and a least-visited eligible store highlight card.

#### 2.5.3 Insights and Platform Health (`SC-015a` to `SC-015d`)

- **`SC-015a` Timing:** Uses **3-hour time blocks only** (no exact purchase timestamps). Displays a `7 x 8` weekday by 3-hour heat map with suppressed overnight cells (`00-03`, `03-06`) shown as muted dashes (`-`), a recording-delay distribution (`Same hour 34%`, `Same day 41%`, `Next day 15%`, `2-3 days 7%`, `4+ days 3%`), and a Seasonal Spend Pulse strip (`Ramadan Prep`, `Eid-ul-Fitr`, `School Start`, `Regular Weeks`).
- **`SC-015b` Spending and Prices:** Displays monthly Ration spend per active user, Ration share (`46%`), MoM and YoY trends, category spend bars (`Ration`, `Food`, `Utilities`, `Transport`, `Household Supplies`, and one combined bar for the other five), a compact 6-month total spend bar index (`Jul` to `Dec`), and a comparable-unit price-rise table (`per kg` and `per L` only) with an explicit callout that non-comparable items (`32%`) are excluded.
- **`SC-015c` Behaviour and Baskets:** Shows typical items per visit (`6.4`), median basket spend, median repeat gap (`14 days`), OCR entry share (`52%`), a frequently bought-together pair table (with minimum `>= 20` baskets support and a suppressed combo row), and the canonical `entry_method` mix (`camera_ocr`, `manual`, `upload_ocr`, `text`, `voice`, `upcoming_payment`).
- **`SC-015d` Platform Quality and Health:** Shows total expenses, active users (`DAU`/`WAU`/`MAU`), OCR scan edit rate (`18.4%`), estimated monthly API cost, six data-completeness progress bars (`Items matched`, `3h Time block`, `Brand identified`, `Store recorded`, `Unit / Pack size`, `Area recorded`), an external service health and cost table (`Receipt OCR`, `Voice Transcription`, `AI Parse & Chat`, **Proposed** `Email Reset`), and the daily `04:00 PKT` aggregation pipeline status strip (`24h` deletion propagation check).

#### 2.5.4 Custom Explorer and Export (`SC-016`)

- **`SC-016` Custom Explorer and Export:** Left panel holds saved filter sets and the Audit Log reminder; right builder exposes only approved fixed choices (`Measure`, `Group by`, `Compare`, `Category`, `Area`, `Date range`) with zero free SQL allowed. Displays the 4-element ranked result table with suppressed rows and **Must Have** `Export CSV` and `Export PDF` buttons that pass through the identical privacy checkpoint service so hidden cells stay hidden in downloaded files (`FR-ANLY-009`).

#### 2.5.5 Governance, Privacy Controls and Settings (`SC-017a` to `SC-017e`)

- **`SC-017a` Shared Catalogues and Aliases:** Tab bar covers all `7` shared lists (`Categories (10)`, `Account Templates`, `Brands`, `Product Types`, `Products`, `Stores (18)`, `Areas (12)`). Displays canonical store names with alternate spellings, search and `+ Add Store`, a reference list of the `10` default categories in the same order as Section 6 of `guide/APP_OVERVIEW.md`, and a `TO BE DECIDED` governance notice regarding deletion of catalogue entries already linked to historical expenses.
- **`SC-017b` Account Status and Support:** Enforces exact email lookup only (no user browsing). Shows only `Account Status`, `Join Month` (month precision only) and `City Summary` count, alongside a locked red `403 Forbidden` strip confirming zero access to personal spending records, receipts, budgets or internal User IDs. Includes `Suspend Account` (opens confirmation pattern in `STATE-09`), `Reactivate Account` (disabled while active), and `Send Password Reset` (**Proposed** external email service).
- **`SC-017c` Immutable Audit Log:** Read-only, append-only record showing `Timestamp (PKT)`, `Admin`, `Action`, `Target Summary` and `Filter / Rule Snapshot` in `JetBrains Mono`. Contains zero edit or delete controls, supports filtering and read-only CSV export, and states explicitly that passwords, API keys, raw OCR text and private spending amounts are never logged.
- **`SC-017d` Privacy Thresholds and Safety Floor:** Dedicated governance screen holding `FR-ADMIN-006` / `US-024` (moved out of `SC-014` per `DEC-008`). Provides **raise-only** steppers for `Minimum Distinct Users` (default `10`, hard floor `>= 5`), `Minimum Purchases` (default `20`), `Area Report Window` (`>= 7d` locked) and `Rare Product / Brand Area Window` (`>= 30d` locked), plus a permanently locked `ALWAYS ON` privacy toggle and an automatic-protections checklist.
- **`SC-017e` Admin Profile and Settings:** Opened from the top-right `SM Admin` profile cluster on every authenticated screen. Displays Admin identity, role scope (`No access to personal data`), **Proposed** 2FA status, locked `15`-minute idle session countdown, **`Sign Out Now`** (returns to `SC-013`), browser display defaults (`Default City`, `Default Period`, locked `PKR / Rs.`, `Table Density`), read-only environment metadata, and the **10-tile System Edge States QA Switcher** linking straight to `STATE-01` through `STATE-10`.

### 2.6 System, Error, Empty, Loading and Edge-Case Screens (`STATE-01` to `STATE-10`)

Table 8 documents all **10 edge-case and system state screens** designed on page `03 Admin Dashboard (1440px)` and reachable directly from `SC-017e`.

**Table 8: Admin Dashboard System and Edge-Case Screen Inventory (10 Screens)**

| Code | Screen | Figma Link | Trigger Condition | Expected UI Behaviour | Recovery Path | Linked Requirements |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `STATE-01` | Narrow Filter and `<7d` Area Blocked | [Node `21-3804`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-3804) | Area window `< 7` days or narrow filter `< 10u / 20p` in `SC-016` | Blocks query, lists triggered rules, disables `CSV`/`PDF` exports, shows zero partial figures | `Widen to 30 Days & All Lahore Areas` -> `SC-016` | `FR-ANLY-008`, `FR-ANLY-009`, `FR-PRIV-002`, `FR-PRIV-003` |
| `STATE-02` | Privacy Service Offline (Fail-Closed) | [Node `21-3968`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-3968) | Privacy verification service unreachable (`HTTP 503`) | Shows red `Privacy check: OFFLINE` pill, pauses all charts and exports, leaks `0` unverified rows | `Retry Privacy Check` / `Back to Overview` -> `SC-014a` | `FR-ANLY-009`, `FR-PRIV-002` |
| `STATE-03` | `403 Forbidden` and `15m` Idle Timeout | [Node `21-4111`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4111) | Admin idle for `15` min or attempts personal-data API | Shows modal over dimmed screen with the `403` backend wall strip below it. The left rail cannot be used | `Return to Admin Sign In` -> `SC-013` | `FR-ADMIN-001`, `FR-PRIV-001`, `NFR-SEC-006` |
| `STATE-04` | Account Not Found and Empty Audit Log | [Node `21-4293`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4293) | No email match (`SC-017b`) or no filtered log rows (`SC-017c`) | Calm empty state explaining exact-match lookup only / intact read-only logs | `Clear Lookup` -> `SC-017b`; `Reset Filters` -> `SC-017c` | `FR-ADMIN-003`, `FR-ADMIN-004` |
| `STATE-05` | `404` Page Not Found (`/admin/*`) | [Node `21-4666`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4666) | Unrecognised Admin route | Shows `HTTP 404`, attempted path and separation note for User app routes | `Return to Overview`, `Open Custom Explorer`, `Admin Settings` | `FR-PRIV-001` |
| `STATE-06` | Auth Failure, Invalid 2FA and Lockout | [Node `21-4797`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4797) | `5` consecutive failed sign-in or 2FA attempts on `SC-013` | Locks sign-in button with `14:32` countdown, flags inputs, logs event to `SC-017c` | `Back to Normal Sign In` -> `SC-013` | `FR-ADMIN-001`, `NFR-SEC-006` |
| `STATE-07` | Query Rate Limit Exceeded (`HTTP 429`) | [Node `21-4868`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-4868) | Rapid repeated queries (`> 30` queries / `5` min) | Pauses queries with `00:45` cooldown to stop differencing probes; logs event | `Return to Overview` -> `SC-014a`; `View Audit Log` -> `SC-017c` | `FR-ANLY-008`, `FR-PRIV-003`, `NFR-SEC-006` |
| `STATE-08` | Loading Skeletons and Delayed Refresh | [Node `21-5011`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-5011) | Daily `04:00 PKT` pre-aggregation job still running | Displays KPI/chart skeleton placeholders and amber delay banner (no unverified figures) | `View Loaded Overview` -> `SC-014a` | `NFR-PERF-003` |
| `STATE-09` | Confirmation Modal and Success Toasts | [Node `21-5223`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-5223) | Suspending account (`SC-017b`) or completing export/edit/raise | Requires reason dropdown and impact checklist before suspend; shows `4` success toast patterns | `Cancel` -> `SC-017b` | `FR-ADMIN-002`, `FR-ADMIN-003`, `FR-ADMIN-006`, `FR-ANLY-009` |
| `STATE-10` | Desktop-Only Viewport Guard (`<1024px`) | [Node `21-5404`](https://www.figma.com/design/DKfTedf0DulPLM6Np05bb5?node-id=21-5404) | Opening `/admin` on a phone or narrow browser (`390px` preview) | Explains desktop requirement for legible analytics/tables and points Users to Android app | `Return to Admin Sign In` -> `SC-013`; `Continue in Desktop Preview` -> `SC-014a` | `FR-PRIV-001` |

### 2.7 Interactive Prototype Flows

The clickable Figma prototype connects all `25` frames using `DISSOLVE` (`0.15s`, `EASE_OUT`) transitions (`329` wired interactions on screen frames, plus `182` inside the reusable `AdminSidebar` component set for `511` total links on page `03`):

- **Sign-in flow:** `SC-013` -> **`Sign in to Admin Dashboard`** -> `SC-014a`.
- **Left-rail navigation:** All `13` navigation items (`Overview`, `Geography`, `Products & Brands`, `Stores`, `Timing`, `Spending & Prices`, `Behaviour & Baskets`, `Platform Quality`, `Custom Explorer`, `Catalogues`, `Account Status`, `Audit Log`, `Privacy Limits`) switch seamlessly between all authenticated views and shell states.
- **Privacy wall shortcut:** Clicking the bottom-left `Privacy wall: ON` badge on any authenticated screen opens `SC-017d` (`Privacy Limits`).
- **Account and Settings shortcut:** Clicking the top-right `SM Admin` profile cluster on all `20` authenticated and shell state screens opens `SC-017e` (`Admin Profile & Settings`), where **`Sign Out Now`** returns to `SC-013`.
- **QA State Switcher:** Clicking any of the `10` tiles (`STATE-01` to `STATE-10`) inside `SC-017e` jumps straight to that system or edge-case screen, and each state screen includes working recovery buttons back to normal flows.
### 2.8 Exported Admin Dashboard Screen Sheets

Figures 16 to 22 show exported snapshots of all `25` Admin Dashboard frames from page `03 Admin Dashboard (1440px)` of the shared Figma file.

![SC-013 Admin Sign In](images/admin-dashboard/sc-013.png)

**Figure 16: `SC-013` Admin Sign In (Two-Step Authentication)**

![SC-014a to SC-014d Core Analytics](images/admin-dashboard/sc-014.png)

**Figure 17: `SC-014a` to `SC-014d` Overview, Geography, Products and Brands, and Stores**

![SC-015a to SC-015d Insights and Platform Health](images/admin-dashboard/sc-015.png)

**Figure 18: `SC-015a` to `SC-015d` Timing, Spending and Prices, Behaviour and Baskets, and Platform Quality**

![SC-016 Custom Explorer and Export](images/admin-dashboard/sc-016.png)

**Figure 19: `SC-016` Custom Explorer and CSV/PDF Export**

![SC-017a to SC-017e Governance, Privacy Limits and Settings](images/admin-dashboard/sc-017.png)

**Figure 20: `SC-017a` to `SC-017e` Catalogues, Account Status, Audit Log, Privacy Limits and Settings**

![STATE-01 to STATE-05 Guardrails, Outages, Timeouts and 404](images/admin-dashboard/states-01-05.png)

**Figure 21: `STATE-01` to `STATE-05` Guardrail Blocked, Privacy Offline, 403 Timeout, Empty States and 404**

![STATE-06 to STATE-10 Auth Lockout, Rate Limit, Loading, Confirmations and Viewport Guard](images/admin-dashboard/states-06-10.png)

**Figure 22: `STATE-06` to `STATE-10` Auth Lockout, Rate Limit, Loading Skeletons, Confirmations and Narrow Viewport Guard**
