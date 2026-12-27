# DailyKhata: Data and Dataset Requirements

| Field | Details |
| :--- | :--- |
| **Version** | 0.1 |
| **Date** | 27 December 2026 |
| **Status** | Draft |
| **Authors** | Saad Mughal |

## 1. Purpose and Architectural Data Separation

This document defines the data groups, field dictionaries, integrity rules, retention rules and test datasets for **DailyKhata**. It is derived strictly from [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md) (Sections 3.2, 4 to 16, 19 and 20) and linked to the requirements in [`SRS.md`](SRS.md) and [`USE_CASES_AND_USER_STORIES.md`](USE_CASES_AND_USER_STORIES.md).

Nothing has been built or measured yet. All schema elements below are requirements for design, and the full Entity Relationship Diagram (ERD) belongs in `docs/DATABASE_DESIGN.md` later.

### 1.1 Personal Data vs Anonymous Admin Statistics

DailyKhata separates data into two isolated zones to enforce `FR-PRIV-001` to `FR-PRIV-005`, `NFR-SEC-004` and `NFR-SEC-005`:

| Data Zone | Contents | Who Can Read | Access Enforcement |
| :--- | :--- | :--- | :--- |
| **Personal Operational Zone** | User accounts, expenses, expense analytics details, receipt items, hidden double-entry bookkeeping, budgets, upcoming bills, Personal Money Assistant chats, and (if built later) optional receipt photos | Only the owning **User** (for their own records only). Admin gets basic account status, join month and city counts only for account management (`FR-ADMIN-003`). | Every request verifies ownership (`FR-AUTH-005`). Admin logins receive `403 Forbidden` on all personal User services (`FR-PRIV-001`). |
| **Anonymous Admin Statistics Zone** | Separate anonymous basket, item and daily summary tables built from clean shared catalogue names only | **Admin** only, through a single privacy checkpoint service (`FR-PRIV-002`) | Read through an isolated database account that has zero permission to read personal tables (`FR-PRIV-001`). No names, emails, user IDs, free text, receipt text, notes, photos, GPS, street addresses or exact timestamps enter these tables (`FR-PRIV-004`). A changing one-way code is used only to count distinct Users. |

*Note:* The database engine is not finalised yet (candidate choices: PostgreSQL or SQLite per Section 19 of `guide/APP_OVERVIEW.md`). Whichever engine is selected must enforce the isolated Admin database account described above.

---

## 2. Data Dictionary (Section 15 Data Groups)

This section covers every data group listed in Section 15 of [`../guide/APP_OVERVIEW.md`](../guide/APP_OVERVIEW.md). Data types are logical (engine-independent) types.

### 2.1 User Account

Stores login credentials, role, consent record and optional home location (`UC-001` to `UC-004`, `UC-017`, `UC-022`; `FR-AUTH-001` to `FR-AUTH-011`, `FR-ADMIN-001`, `FR-ADMIN-003`, `NFR-SEC-001`, `NFR-SEC-006`).

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | Identifier | Required | Unique; never placed in anonymous statistics tables | System-generated |
| `email` | String (email) | Required | Valid email format; unique; used for login, verification, password reset and Admin status lookup | User input (Admin cannot self-register) |
| `password_hash` | String | Required | Stored as a cryptographic hash only (`NFR-SEC-001`); pre-hash length 12 to 64 characters for Users; stronger Admin password rules `TO BE DECIDED` | System-hashed from User/Admin input |
| `display_name` | String | Required | Non-empty text; max length `TO BE DECIDED` (`FR-AUTH-006`) | User input; editable in settings |
| `default_month` | Year-Month (`YYYY-MM`) | Required | Valid calendar month | User setting; used on Home/summary views |
| `role` | Enum | Required | `user` or `admin`; Admin accounts created directly by the team only | System-assigned |
| `status` | Enum | Required | `active` or `suspended` | System-managed; Admin can toggle |
| `email_verified` | Boolean | Required | Default `false` until verification succeeds | Email verification flow (Email service **Proposed**) |
| `agreed_policy_version` | String | Required | Must match current policy version at sign-up and after major updates | In-app **I agree** screen (`FR-AUTH-002`) |
| `agreed_policy_date` | Timestamp (UTC) | Required | Recorded when User taps **I agree**; Play Store install is not consent | System-recorded at consent |
| `home_city` | Catalogue Reference | Optional | City name from Areas catalogue; never a street address | User profile setting |
| `home_area` | Catalogue Reference | Optional | Neighbourhood/area from Areas catalogue; used only to suggest location, never proof of purchase location | User profile setting |
| `deleted_at` | Timestamp (UTC) | Optional | Null while active; when set, account is hidden at once and erased within 24 hours (`NFR-REL-002`) | Deletion flow |

### 2.2 Expense

Stores each confirmed personal expense saved by a User (`UC-005` to `UC-011`, `UC-015`; `FR-ENTRY-001` to `FR-ENTRY-010`, `FR-OCR-002`, `FR-LEDGER-001` to `FR-LEDGER-003`). Nothing enters this table until the User reviews the **Draft** and taps **Save**.

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `expense_id` | Identifier | Required | Unique | System-generated |
| `owner_id` | Reference (`User Account`) | Required | Must belong to the authenticated User (`FR-AUTH-005`) | Authenticated session |
| `purchase_date` | Date (`YYYY-MM-DD`) | Required | Today or earlier in Pakistan time (`Asia/Karachi`); no future dates; decides the expense month | User entry or receipt OCR |
| `saved_at` | Timestamp (UTC) | Required | System timestamp when **Save** is confirmed | System-generated |
| `store_name` | String | Optional | Displayed as `"Not recorded"` when empty | User entry or receipt OCR |
| `total` | Decimal (2 places) | Required | Strictly greater than `0.00` (PKR); must equal sum of items + tax + service charge + rounding + adjustments exactly | User entry or reconciled receipt Draft |
| `category_id` | Reference (`Category`) | Required | Must link to an active category and its hidden category-level account | Suggested by system, confirmed by User |
| `payment_method` | Enum | Required | Exactly one of `Cash` (default) or `Bank/Card`; label only, no bank link or balance | User choice |
| `original_receipt_text` | Text | Optional | Immutable once read by OCR; never modified by later Draft edits (`FR-OCR-002`) | OCR output (null for non-OCR entries) |
| `tax_amount` | Decimal (2 places) | Optional | Non-negative; stored as a separate line and excluded from product price history | Receipt OCR or User correction |
| `service_charge` | Decimal (2 places) | Optional | Non-negative; stored as a separate line and excluded from product price history | Receipt OCR or User correction |
| `rounding_adjustment` | Decimal (2 places) | Optional | Signed adjustment used to reconcile printed bill total exactly | Receipt OCR or User correction |
| `bill_discount` | Decimal (2 places) | Optional | Non-negative; shared proportionally across items (leftover paisa assigned to the largest item) | Receipt OCR or User correction |
| `edit_version` | Integer | Required | Starts at `1`; incremented on every edit to detect edit conflicts (`FR-LEDGER-003`) | System-managed |
| `deleted_at` | Timestamp (UTC) | Optional | Null while active; hidden at once when set, erased within 24 hours (`NFR-REL-002`) | Delete flow |

### 2.3 Expense Analytics Details

Stores non-mandatory analytical metadata linked 1:1 to an **Expense** (`FR-ENTRY-009`, `FR-ENTRY-010`, `FR-ANLY-001` to `FR-ANLY-006`). Users are never forced to fill optional details.

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `expense_id` | Reference (`Expense`) | Required | Unique 1:1 link to `Expense` | System-generated |
| `city` | Catalogue Reference | Optional | Shown as `"Not recorded"` when empty | Receipt, User, or optional home city |
| `area` | Catalogue Reference | Optional | Shown as `"Not recorded"` when empty | Receipt, User, or optional home area |
| `location_source` | Enum | Optional | Records how city/area was obtained (for example receipt text, User input, or home area suggestion); home area never proves purchase location | System-assigned |
| `purchase_time` | Time (`HH:MM`) | Optional | Valid time in `Asia/Karachi`; never guessed when missing | Receipt OCR or User entry |
| `purchase_time_source` | Enum | Optional | Records how time was obtained (for example receipt text or User input) | System-assigned |
| `store_id` | Reference (`Store`) | Optional | Clean catalogue link for grouping alternate spellings | Matched from Store catalogue |
| `entry_method` | Enum | Required | Exactly one of `camera_ocr`, `upload_ocr`, `manual`, `text`, `voice`, `upcoming_payment` | System-recorded at Draft creation |
| `edited_after_scan` | Boolean | Required | `true` if the User modified OCR-extracted fields before saving; `false` otherwise | System-recorded for scan correction health metric |
| `item_count` | Integer | Required | Count of saved receipt line items (`>= 0`) | System-calculated |
| `completeness_flags` | Structured flags | Required | Booleans indicating presence of items, store, area, time, brand and unit (`FR-ADMIN-005`) | System-calculated |

### 2.4 Receipt Item (Exact 15 Details and 7-Layer Separation)

Stores each line item extracted or entered on a receipt (`UC-008`, `UC-009`, `UC-012`; `FR-PRICE-001` to `FR-PRICE-003`).

**Table 1: Seven Things Kept Separate (`guide/APP_OVERVIEW.md`, Section 7.1)**

| Layer | Meaning | Example |
| :--- | :--- | :--- |
| 1. Original receipt text | Exact unedited printed text from OCR | `SURF XL 1KG` |
| 2. Clean item name | Cleaned human-readable item name | `Surf Excel 1kg` |
| 3. Exact product | Distinct product combining brand and pack size | `Surf Excel 1kg` |
| 4. Brand | Manufacturer or brand identity | `Surf Excel` |
| 5. General product type | Canonical product type for cross-brand grouping | `Laundry Detergent` |
| 6. Category | User-facing spending category | `Household Supplies` |
| 7. Hidden account | Category-level account in the Chart of Accounts | Set by the system (hidden from Users) |

**Table 2: Exact 15 Receipt Item Fields (`guide/APP_OVERVIEW.md`, Section 7.2)**

Every receipt item record saves all 15 exact field names listed below:

| # | Exact Field Name | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `product_name` | String | Optional | Clean item name; distinct brands and pack sizes are never merged | OCR cleanup or User edit |
| 2 | `brand` | Catalogue Reference | Optional | Shown as `"Not recorded"` when missing | Matched to Brand catalogue or User edit |
| 3 | `canonical_product_type` | Catalogue Reference | Optional | General product type (for example `Laundry Detergent`) | Matched to Product Type catalogue |
| 4 | `merchant` | String / Reference | Optional | Store name from receipt; shown as `"Not recorded"` when missing | Receipt OCR or User edit |
| 5 | `date` | Date (`YYYY-MM-DD`) | Required | Matches parent `Expense.purchase_date`; no future dates | Inherited from `Expense` |
| 6 | `quantity` | Decimal | Optional | Must be `> 0` when recorded; **never guessed as `1` when unknown** | Receipt OCR or User edit |
| 7 | `unit` | String / Enum | Optional | Unit label (for example `g`, `kg`, `ml`, `L`, `pcs`); unit comparison runs only when known and convertible | Receipt OCR or User edit |
| 8 | `unit_price` | Decimal (2 places) | Optional | Non-negative price per unit before discount | Receipt OCR or User edit |
| 9 | `discount` | Decimal (2 places) | Required | Non-negative item discount plus allocated share of any whole-bill discount (default `0.00`) | Receipt OCR, allocation rule, or User edit |
| 10 | `net_rate` | Decimal (2 places) | Optional | Price per unit **after** discount; used by **Product Ledger** price history | Calculated when quantity and line total are known |
| 11 | `line_total` | Decimal (2 places) | Required | Final line amount after discount; contributes to exact bill-total check | Receipt OCR or User edit |
| 12 | `category` | Reference (`Category`) | Required | Suggested per item; confirmed or changed by User | System suggestion + User confirmation |
| 13 | `category_level_account` | Reference (`Chart of Accounts`) | Required | Hidden category account; no separate account per product | Derived from `category` |
| 14 | `receipt_id` | Reference (`Expense`) | Required | Links item back to its parent receipt/expense | System-assigned |
| 15 | `original_text` | Text | Required (for OCR) | Raw unedited receipt line text (for example `SURF XL 1KG`); never overwritten | OCR output |

### 2.5 Catalogues (Shared Lists Managed by Admin)

Shared clean reference lists managed via the **Admin Dashboard** (`UC-021`; `FR-ADMIN-002`, `FR-CAT-002`, `FR-COA-001`). Only clean catalogue names enter anonymous Admin statistics (`FR-PRIV-004`).

| Catalogue | Key Fields | Notes / Rules |
| :--- | :--- | :--- |
| **Categories** | `category_id`, `name`, `account_id`, `is_active` | Default 10 categories: **Ration**, **Food**, **Transport**, **Utilities**, **Healthcare**, **Household Supplies**, **Education**, **Clothing**, **Entertainment**, **Other**. (`Ration` and `Food` are separate.) Deletion behaviour when in use is `TO BE DECIDED` (`FR-CAT-002`). |
| **Chart of Accounts** | `account_id`, `account_name`, `account_type` (asset, liability, expense), `is_template` | Hidden money groups; liabilities supported in schema only (Version 1 screens offer only Cash and Bank/Card). |
| **Brands** | `brand_id`, `canonical_name`, `is_active` | Canonical brand names; never merged across distinct brands. |
| **Product Types** | `product_type_id`, `canonical_name` | General product groups (for example `Laundry Detergent`) used for brand share analytics. |
| **Products** | `product_id`, `canonical_name`, `brand_id`, `product_type_id`, `pack_size`, `unit`, `category_id` | Exact product keeps brand and pack size distinct; links to a category account, never one account per product. |
| **Stores** | `store_id`, `canonical_name`, `store_type`, `area_id`, `alternate_spellings` | Maps variant receipt spellings to one clean store record. |
| **Areas** | `area_id`, `city`, `neighbourhood`, `zone`, `alternate_spellings` | City and neighbourhood only (no street addresses or GPS). |

### 2.6 Bookkeeping (Hidden Double-Entry)

Records the balanced accounting entries automatically behind every saved, edited or deleted **Expense** (`FR-COA-001`, `FR-COA-002`, `FR-LEDGER-003`). Users never see account codes, debits, credits or journals.

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `journal_entry_id` | Identifier | Required | Unique | System-generated |
| `owner_id` | Reference (`User Account`) | Required | Scoped to owning User | Inherited from `Expense` |
| `expense_id` | Reference (`Expense`) | Required | Links to the saved/updated expense | System-assigned |
| `entry_date` | Date (`YYYY-MM-DD`) | Required | Matches `Expense.purchase_date` | System-assigned |
| `account_id` | Reference (`Chart of Accounts`) | Required | Category-level expense account or payment-source asset account (`Cash` / `Bank/Card`) | System-mapped |
| `debit_amount` | Decimal (2 places) | Required | `>= 0.00` | System-calculated |
| `credit_amount` | Decimal (2 places) | Required | `>= 0.00` | System-calculated |

**Balance invariant:** For every `journal_entry_id`, `sum(debit_amount) == sum(credit_amount)` exactly. If imbalanced or any part of save fails, the entire transaction rolls back (`FR-COA-002`, `NFR-REL-001`).

### 2.7 Monthly Budget

Stores overall and per-category monthly spending budgets (`UC-013`; `FR-BUD-001` to `FR-BUD-004`).

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `budget_id` | Identifier | Required | Unique | System-generated |
| `owner_id` | Reference (`User Account`) | Required | Scoped to owning User | Authenticated session |
| `month` | Year-Month (`YYYY-MM`) | Required | Valid calendar month | User choice |
| `category_id` | Reference (`Category`) | Optional | Null means **overall monthly budget**; non-null means category budget; unique per `(owner_id, month, category_id)` | User choice |
| `amount` | Decimal (2 places) | Required | Positive PKR amount (whether `0.00` is allowed is `TO BE DECIDED`, `FR-BUD-001`) | User input |

**Derived values (not stored as duplicates):** percentage used (`80%` warning, `100%` alert; never blocks saving) and **Available to spend** = `Budget - Spent this month - Unpaid bills` (current month plus overdue).

### 2.8 Upcoming Bill

Stores future one-time bills (`UC-014`, `UC-015`; `FR-BILL-001` to `FR-BILL-004`). Unpaid bills are **not** expenses and do not appear in history, totals or bookkeeping.

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `bill_id` | Identifier | Required | Unique | System-generated |
| `owner_id` | Reference (`User Account`) | Required | Scoped to owning User | Authenticated session |
| `name` | String | Required | Non-empty description | User input |
| `expected_amount` | Decimal (2 places) | Required | Strictly greater than `0.00` (PKR) | User input |
| `due_date` | Date (`YYYY-MM-DD`) | Required | Valid date; whether past dates are allowed on creation is `TO BE DECIDED` (`FR-BILL-001`) | User input |
| `category_id` | Reference (`Category`) | Required | Valid active category | User choice |
| `status` | Enum | Required | `unpaid`, `overdue` (after due date while unpaid), or `paid` (only after **Mark as paid** Draft is saved) | System-managed; never auto-paid |
| `linked_expense_id` | Reference (`Expense`) | Optional | Set only once the **Mark as paid** Draft is saved; prevents double counting | System-assigned |

### 2.9 Chat (Personal Money Assistant)

Stores conversation history between a User and the read-only **Personal Money Assistant** (`UC-016`; `FR-AI-001` to `FR-AI-005`).

| Field | Logical Type | Required / Optional | Validation Rule | Source / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `message_id` | Identifier | Required | Unique | System-generated |
| `owner_id` | Reference (`User Account`) | Required | Scoped to owning User | Authenticated session |
| `sender` | Enum | Required | `user` or `assistant` | System-assigned |
| `message_text` | Text | Required | Assistant replies separate **facts**, **calculations** and **suggestions**; never contains other Users' records | User prompt or AI response |
| `created_at` | Timestamp (UTC) | Required | Preserves conversation ordering | System-generated |

### 2.10 Receipt Photo (Optional Scope Note)

Section 15 of `guide/APP_OVERVIEW.md` mentions linking an image file (`JPEG` or `PNG`, up to 10 MB) to an expense as an **Optional (Should Have)** feature (`Saved receipt photo archive`, Section 17). In **Deliverable 4**, persistent photo archiving is excluded from Must Have scope; uploaded images are only validated and sent to OCR during draft creation (`FR-OCR-001`). If built later, deleted photos must be erased within 24 hours (`NFR-REL-002`).

### 2.11 Admin Operational Data

Stores Admin-only governance and configuration records (`UC-017` to `UC-023`; `FR-ADMIN-001` to `FR-ADMIN-007`, `FR-ANLY-008`, `FR-PRIV-002`).

| Table | Key Fields | Rules |
| :--- | :--- | :--- |
| **Activity Log (Audit Log)** | `log_id`, `admin_id`, `action_type` (login, search, filter, export, list change, account action), `target_summary`, `filter_snapshot`, `timestamp` | Append-only and **uneditable** (`FR-ADMIN-004`). Must never contain passwords, secret keys or private User financial amounts (`NFR-SEC-004`). |
| **Saved Report Filters** | `filter_set_id`, `admin_id`, `name`, `measure`, `group_by`, `filters_json`, `comparison`, `created_at` | Stores only fixed **Custom Explorer** options; never raw SQL or free-form queries (`FR-ANLY-008`). |
| **Privacy Settings** | `setting_id`, `min_users` (default `10`, floor `5`), `min_purchases` (default `20`), `min_area_days` (`7`), `min_rare_area_days` (`30`), `updated_by`, `updated_at` | Admin can **raise** limits only; cannot lower user minimum below `5` or turn privacy off (`FR-ADMIN-006`). |

### 2.12 Anonymous Statistics Tables (Isolated Zone)

Populated via an anonymisation pipeline and queried **only** by the isolated Admin database account (`FR-PRIV-001` to `FR-PRIV-005`, `FR-ANLY-001` to `FR-ANLY-009`, `NFR-PERF-003`).

| Table | Key Fields | Privacy Guarantees |
| :--- | :--- | :--- |
| **Anonymous Basket** | `basket_key`, `rotating_user_hash`, `purchase_month`, `purchase_week`, `weekday`, `hour_block` (3-hour block), `recording_delay_group`, `city`, `neighbourhood`, `store_id`, `store_type`, `entry_method`, `item_count`, `basket_total`, `edited_after_scan`, `completeness_flags` | No `user_id`, name, email, free text, GPS, street address or exact timestamp. Rotating one-way code counts distinct Users only. |
| **Anonymous Item** | `basket_key`, `product_id`, `brand_id`, `product_type_id`, `category_id`, `quantity`, `unit`, `net_rate`, `line_total`, `discount_flag`, `discount_rate` | Clean catalogue references only; no `original_text` or free text. |
| **Pre-aggregated Daily Summary** | `summary_date`, `dimension_keys`, `distinct_users_rounded`, `purchase_count_rounded`, `total_spend`, `avg_spend`, `median_spend`, `avg_unit_price`, `avg_quantity`, `discount_rate`, `suppressed_flag` | Refreshed at least once per day (`NFR-PERF-003`). Served exclusively through the privacy checkpoint service (minimum 10 users / 20 purchases, complementary suppression, rounding to nearest 5). |

---

## 3. High-Level Entity Relationships

The full ERD belongs in `docs/DATABASE_DESIGN.md` later. At the requirements stage, the high-level relationships are:

| Entity A | Relationship | Entity B | Key Rule |
| :--- | :--- | :--- | :--- |
| `User Account` | `1 : N` | `Expense` | Each expense belongs to exactly one User; no shared logins |
| `Expense` | `1 : 1` | `Expense Analytics Details` | Stores source metadata, `entry_method` and completeness flags |
| `Expense` | `1 : N` | `Receipt Item` | Receipt expenses store line items; category totals use items (never items + bill total) |
| `Expense` | `1 : N` | `Journal Entry Lines` | Every saved/edited expense produces balanced debits and credits |
| `Category` | `1 : 1` (or `N : 1`) | `Chart of Accounts` | Products link to category-level accounts, never per-product accounts |
| `Product` | `N : 1` | `Brand`, `Product Type`, `Category` | Keeps brand, pack size and general type separate |
| `Store` | `N : 1` | `Area` | Uses clean shared lists with alternate spellings |
| `User Account` | `1 : N` | `Monthly Budget` | One overall budget plus up to one budget per category per month |
| `User Account` | `1 : N` | `Upcoming Bill` | One-time future bills; optional `0 : 1` link to `Expense` once marked paid |
| `User Account` | `1 : N` | `Chat Message` | Read-only Personal Money Assistant history scoped to owner |
| `Admin` | `1 : N` | `Activity Log`, `Saved Report Filters` | Admin actions logged append-only; no link to personal financial tables |
| `Personal Operational Zone` | `Anonymised ETL (no FK)` | `Anonymous Statistics Zone` | No foreign key back to `user_id`; deletions propagate within 24 hours |

---

## 4. Data Integrity, Accounting and Price Rules

All rules below are **Must Have** obligations from `guide/APP_OVERVIEW.md` (Sections 5.1, 5.3, 6, 7.3, 8, 9, 10 and 11):

1. **Positive PKR amounts:** Every expense amount and expected bill amount must be strictly above `0.00`, with at most 2 decimal places (`FR-ENTRY-005`).
2. **No future expense dates:** Expense `purchase_date` must be today or earlier in Pakistan time (`Asia/Karachi`). Relative words such as `"yesterday"` use `Asia/Karachi`. The purchase date decides the expense month (`FR-ENTRY-002`, `FR-ENTRY-005`).
3. **Exact bill-total reconciliation:** On receipts, `sum(line_total) + tax_amount + service_charge + rounding_adjustment == total` exactly. A Draft that does not balance cannot be saved (`FR-ENTRY-007`).
4. **Discount allocation:** Item-level discounts stay on their item. A whole-bill discount is shared proportionally across items by price, with any leftover paisa assigned to the largest item (`FR-ENTRY-007`).
5. **Tax and service lines:** Recorded separately and included in spending totals, but **excluded** from product price history (`FR-ENTRY-007`).
6. **No partial payments, income or refunds:** Partly paid bills, income entries, refunds and cash/bank balances are out of scope (`FR-ENTRY-006`).
7. **No double counting:** Category totals sum receipt items, never items plus the bill total (`FR-LEDGER-004`). Unpaid bills never count in totals or bookkeeping (`FR-BILL-002`).
8. **Balanced double-entry:** Every journal entry must have equal total debits and credits; failed saves roll back atomically (`FR-COA-002`, `NFR-REL-001`).
9. **Optimistic conflict protection:** Editing an expense checks `edit_version` and warns the User if the record changed elsewhere (`FR-LEDGER-003`).
10. **Strict product identity and pricing:** Unknown quantities are **never guessed as `1`**. Different brands and pack sizes are **never merged**. Price history uses **net rate after discount**. Unit-price comparisons occur only when units are known and convertible (for example `500 g` vs `1 kg`) (`FR-PRICE-001` to `FR-PRICE-003`).
11. **Missing values stay explicit:** Unrecorded brand, store, area, pack size or time remain null in storage and display as `"Not recorded"` (`FR-ENTRY-009`).

---

## 5. Retention, Deletion and Privacy Controls

| Rule | Target / Requirement | Source |
| :--- | :--- | :--- |
| Deleted expense or account visibility | Hidden immediately upon confirmation | `guide/APP_OVERVIEW.md`, Section 16; `NFR-REL-002` |
| Live data and optional photo erasure | Erased within **24 hours** | `guide/APP_OVERVIEW.md`, Section 16; `NFR-REL-002` |
| Admin anonymous statistics update | Deleted expenses and accounts removed within **24 hours** | `guide/APP_OVERVIEW.md`, Section 14; `FR-PRIV-005` |
| Backup expiry | Encrypted backups expire within **30 days** | `guide/APP_OVERVIEW.md`, Section 16; `NFR-REL-002` |
| Chat history retention | Kept with the account until the User deletes it or deletes their account | `guide/APP_OVERVIEW.md`, Section 12; `FR-AI-004` |
| k-anonymity minimum group size | At least **10 distinct users** and **20 purchases** (Admin can raise; user floor is **5**; privacy cannot be disabled) | `guide/APP_OVERVIEW.md`, Section 14; `FR-PRIV-002`, `FR-ADMIN-006` |
| Complementary suppression and rounding | Hide a second row if a total would reveal a hidden row; round small user and purchase counts to the nearest **5** | `guide/APP_OVERVIEW.md`, Section 14; `FR-PRIV-003` |
| Minimum time windows | Area reports >= **7 days**; rare product/brand reports by area >= **30 days**; narrow filter combinations blocked | `guide/APP_OVERVIEW.md`, Section 14; `FR-PRIV-003` |
| Rough location and time buckets | City and neighbourhood only; **3-hour** time blocks; no GPS, street address or exact timestamp | `guide/APP_OVERVIEW.md`, Section 14; `FR-PRIV-004` |
| Single privacy checkpoint | Every chart, report and `CSV`/`PDF` export passes through one privacy service; hidden cells never show as `0` | `guide/APP_OVERVIEW.md`, Section 13.4, 14 |

---

## 6. Datasets, Test Data and Storage Volume

### 6.1 OCR Evaluation Set (20 Clear English Printed Receipts)

| Attribute | Details |
| :--- | :--- |
| **Purpose** | Measure pre-edit OCR extraction accuracy before User corrections (`NFR-PERF-004`) |
| **Composition** | **20 clear printed receipts** in English or Latin letters, typically 3 to 12 items each (printed Urdu receipts are not promised) |
| **Accuracy targets** | At least **85%** of final totals and **70%** of item lines correct before User edits (**targets**, not measured results) |
| **Source** | `TO BE DECIDED: Confirm how the 20 clear English printed receipts will be collected and anonymised without exposing personal data.` |
| **Licence** | `TO BE DECIDED: Confirm usage rights/consent for any real receipts or whether synthetic printed receipts will be used.` |
| **Preparation** | `TO BE DECIDED: Confirm ground-truth labelling format (JSON/CSV) and who verifies each receipt line.` |

### 6.2 Synthetic Admin Demo Dataset

| Attribute | Details |
| :--- | :--- |
| **Purpose** | Demonstrate and test the **Admin Dashboard** safely without real User data (`FR-ADMIN-007`) |
| **Contents** | Made-up Users, receipts and baskets spread across Pakistani urban areas such as **DHA**, **Bahria Town** and **Johar Town**, using realistic catalogue entries (brands, stores, categories, product types) and time patterns (weekday/hour blocks, recording delays, seasonal variation) |
| **Labelling rule** | Every screen displaying generated data must show a clear **"Synthetic Demo Mode"** label (`FR-ADMIN-007`). Real privacy limits remain enabled for real User data. |

### 6.3 Personal Money Assistant Evaluation Set

- Fixed test questions covering totals, period comparisons, budget status, upcoming bills, unit-price comparisons and zero-division edge cases.
- Target: **100% correct calculations** when each question is repeated **3 times** (`NFR-REL-003`; **target**, not a measured result).

### 6.4 No Custom Model Training or Big Data Stack

The team does **not** build or train its own OCR or AI models. Existing third-party or open-source services (for example Google Cloud Vision or Tesseract for OCR, Android speech or cloud STT for voice, and Google Gemini candidate for AI) will be accessed through swappable interfaces (`NFR-COMP-002`). No big data tools (Spark, Hadoop, Kafka) are used.

### 6.5 Storage Volume and Test Load

- **Storage volume estimate:** `TO BE DECIDED: Estimate production database and object-storage size after choosing the database engine, hosting provider and whether optional receipt photo archiving is included.`
- **Test load target (not a storage estimate):** **10 accounts with 1,000 expenses each** used concurrently (`NFR-PERF-001`). This defines a performance testing target, not an expected production storage size.

---

## 7. Open Questions (`TO BE DECIDED`)

| Area | Question |
| :--- | :--- |
| Database engine | `TO BE DECIDED`: Confirm PostgreSQL vs SQLite (`guide/APP_OVERVIEW.md`, Section 19) and verify isolated Admin database-account enforcement. |
| Storage volume | `TO BE DECIDED`: Estimate expected storage volume for databases, backups and any optional receipt images. |
| 20-receipt test set | `TO BE DECIDED`: Confirm source, licence/consent and ground-truth preparation process for the 20 clear English printed receipts. |
| Display name & Admin password rules | `TO BE DECIDED`: Confirm display name constraints (`FR-AUTH-006`) and Admin password/two-step method (`FR-ADMIN-001`, `NFR-SEC-006`). |
| Catalogue deletion | `TO BE DECIDED`: Confirm behaviour if an Admin removes a category or list entry already referenced by saved expenses (`FR-CAT-002`, `FR-ADMIN-002`). |
| Zero budgets & past bills | `TO BE DECIDED`: Confirm whether zero budgets are allowed (`FR-BUD-001`) and whether a new upcoming bill may have a past due date (`FR-BILL-001`). |
| Deletion retry handling | `TO BE DECIDED`: Confirm how a failed removal from anonymous Admin statistics is detected and retried within the 24-hour window (`FR-PRIV-005`). |
