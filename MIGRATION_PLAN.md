# LAMMA — Full-Stack Migration Plan (Phase 0)

Status: **awaiting review and approval.** Nothing is implemented yet.

| | |
|---|---|
| Source (unchanged) | [`eboutros45/FINAL-VERSION-LAMMA_DB-PROJECT`](https://github.com/eboutros45/FINAL-VERSION-LAMMA_DB-PROJECT) at `7d7c895` (JavaFX 21, JDBC, MySQL, schema version 11) |
| Destination | this repository |
| Target | Java 21, Spring Boot, Maven, MySQL, JDBC, Spring Security sessions, HTML/CSS/vanilla JS. One app, one port, `mvn spring-boot:run` |

The audit covered the README and the three reports, `pom.xml`, `database/create_database.sql`, all 11
migrations, every non-UI Java class (read in full or by public API and Javadoc), the JavaFX screens
(by their service calls, navigation and CSS), and the 59 test classes. Where the README and the code
disagree, the plan follows the code.

### Contents

1. [Feature inventory](#1-feature-inventory)
2. [Proposed architecture](#2-proposed-architecture)
3. [Directory and file structure](#3-directory-and-file-structure)
4. [What happens to each existing file](#4-what-happens-to-each-existing-file)
5. [REST API](#5-rest-api)
6. [Database and JDBC](#6-database-and-jdbc)
7. [Authentication and security](#7-authentication-and-security)
8. [Frontend organisation and design direction](#8-frontend-organisation-and-design-direction)
9. [Implementation phases and acceptance criteria](#9-implementation-phases-and-acceptance-criteria)
10. [Risks, limitations and decisions needed](#10-risks-limitations-and-decisions-needed)

---

## 1. Feature inventory

Everything below is implemented in the original code and must keep working. The service methods
named here are the ones the JavaFX screens call; they show where each feature lives today.

### Accounts and sign-in

| Feature | Rules in the code | Original location |
|---|---|---|
| Personal registration | First and last name (1–50 characters). Phone number normalised to digits with the country code (Lebanese local formats accepted). 6-digit PIN entered twice. The user and their PERSONAL wallet ($0.00) are created in one transaction. Duplicate phone numbers are refused. | `RegistrationService`, `PhoneNumbers`, `Pins` |
| Sign-up choice | Personal, or Business shown as "Coming soon". Choosing Business creates nothing. | `SignUpChoiceView` |
| Two-step sign-in | Step 1 checks that the phone number has an account (at most 10 lookups a minute). Step 2 uses a six-box PIN entry that submits on its own and accepts paste. It says how many attempts are left. | `AuthenticationService.findAccount` / `signIn`, `PinEntryView`, `PinInput` |
| Lockout | After 5 wrong PINs, sign-in is blocked for 5 minutes. The counter and lock are saved with `SELECT … FOR UPDATE` on the user row. An unknown number still costs one hash computation, so timing gives nothing away. | `AuthenticationService` |
| PIN storage | PBKDF2-HMAC-SHA256, 600,000 iterations, 16-byte salt, stored as `pbkdf2-sha256$iter$salt$hash`. Compared in constant time. | `PinHasher` |
| Forgot PIN | The app explains that it cannot reset a PIN (there is no SMS or email verification). | `PinEntryView` |
| Account settings | Edit your name. Change your phone number or PIN; both need the current PIN, and a wrong PIN counts towards the same lockout. | `AccountService` |
| Sign out | Ends the in-memory session. | `UserSession` |

### Personal wallet

| Feature | Rules in the code | Original location |
|---|---|---|
| Dashboard (Home) | Balance, Send Money, Add Money, the 6 newest transactions, and a reminder when invitations or payment requests are waiting | `DashboardView`, `WalletService` |
| Wallet detail and history | Up to 100 newest transactions, grouped by day (Today, Yesterday, date). Each row has its type, details, time and an 8-character transfer reference. | `WalletDetailView`, `ActivityRows`, `TransactionLabels` |
| Cash top-up | Amount → review → confirm → success. $0.01 to $10,000.00, cents only. The balance can't pass DECIMAL(15,2). The operation is idempotent through `request_id`. | `TopUpService.cashTopUp` |
| Card top-up | With a saved card or a new card (Luhn check, brand detection, expiry, CVV format). Expired cards are refused. The transaction keeps a copy of the brand and last 4 digits. After a new-card top-up the app offers "Save this card?" with a nickname. | `TopUpService.savedCardTopUp` / `newCardTopUp`, `CardValidator` |
| Payment methods | List, add, rename (nickname only) and remove cards. Only metadata is stored: cardholder, brand, last 4 digits and expiry. The full number and CVV never are. One row per brand, last 4 and expiry for each user. | `PaymentCardService` |
| Send Money | Look up the recipient by phone number and show their name; editing the number clears it. Then amount → review → confirm. Sending to yourself is refused, and so are insufficient funds (re-checked under lock). The operation is idempotent. | `TransferService` |

### Shared wallets

| Feature | Rules in the code | Original location |
|---|---|---|
| Create | Name required. Purpose, description and target amount are optional. One transaction creates the wallet row, the `shared_wallets` row and the creator's OWNER membership. | `SharedWalletService.create` |
| Gift wallet designation | Set only at creation: a registered recipient found by phone, never yourself. Members see "Gift for …". The recipient is not a member. | `SharedWalletService.findGiftRecipient` |
| List and details | Only wallets you are a member of. A non-member gets the same answer as for a wallet that doesn't exist. The details show the members (Owner first) and roles. Completed gifts are listed separately. | `listForMember`, `details` |
| Roles | OWNER: everything. SPENDER: contribute, withdraw, send. CONTRIBUTOR: contribute only. | `MemberRole` |
| Invite by phone | Owner only. One pending invitation per person per wallet (enforced by the database). The invitee accepts (and becomes a Contributor) or declines. The Owner can cancel a pending invitation. | `SharedWalletMembershipService` |
| Invitation code and QR | Owner only. Shows the current code, creates a new one (the old one stops working) or turns codes off. The code is 24 random URL-safe characters, and the QR holds `lamma://join/<code>`. | `currentInviteCode`, `newInviteCode`, `turnOffInviteCode`, `QrCodes` (ZXing) |
| Join with a code | Preview (wallet name and Owner), then a request to join. The Owner approves (the requester becomes a Contributor) or rejects. A request gives no access until it is approved. | `previewInvitation`, `requestToJoin`, `approveJoinRequest`, `rejectJoinRequest` |
| Manage members | The Owner switches members between Contributor and Spender, or removes them. Members can leave. The Owner can't leave, be removed or change role. Every change locks the `shared_wallets` row. | `changeRole`, `removeMember`, `leave` |
| Contribute | Any member, from their personal wallet into the shared wallet | `SharedWalletFundsService.contribute` |
| Withdraw | Owner or Spender, from the shared wallet into their own personal wallet | `withdraw` |
| Send from the shared wallet | Owner or Spender, to any registered user's personal wallet (recipient looked up by phone) | `findRecipient`, `send` |
| Shared history | Any current member, including members of completed gifts. Each row names the member who started the transfer. | `history`, `SharedWalletHistoryView` |

### Expenses and gifts

| Feature | Rules in the code | Original location |
|---|---|---|
| Create expense | Any member. Title (≤80), total, optional notes (≤500), participants (current members). The split is EQUAL (remainder cents go to the lowest user ids, deterministically) or CUSTOM (the shares must add up to the total). Collection is SHARED_WALLET, or REIMBURSEMENT with "paid by" a member whose own share is *covered*. Every share that is owed creates a PENDING payment request. | `ExpenseService.create`, `equalSplit` |
| Expense list and details | Collected, covered and outstanding amounts; each share's state (PAID, PENDING, DECLINED, CANCELLED, COVERED, NOTHING_OWED); the request history; whether you can manage the expense | `list`, `details` |
| My payment requests | Your pending requests in wallets you still belong to | `myPendingRequests` |
| Pay a request | One transfer (EXPENSE_PAYMENT into the shared wallet, or REIMBURSEMENT to the payer's personal wallet). In the same transaction the request becomes PAID. The transfer's `request_id` is `expense-request-<id>`, so a share is never collected twice. | `pay` |
| Decline a request | The payer declines; the share stays unresolved | `decline` |
| Revise | The creator or the Owner re-allocates unresolved shares; the total must stay the same. Paid shares are final. Requests that are replaced become CANCELLED and keep their history. | `revise` |
| Cancel | The creator or the Owner. Pending requests become CANCELLED. Nothing is refunded. | `cancel` |
| Gift delivery | Owner only. The preview shows the recipient and balance, and lists unsettled expenses, which block delivery. The whole balance is sent as GIFT_DELIVERY, pending invitations and join requests are closed, and the wallet becomes COMPLETED (read-only, $0.00), all in one transaction. The confirmed amount must equal the current balance. The `request_id` `gift-delivery-<wallet>` makes delivery idempotent. | `GiftDeliveryService` |
| Completed gift history | Every member can still read a delivered gift's history | `deliveryFor`, `WalletsView` |

### Contacts and appearance

| Feature | Rules in the code | Original location |
|---|---|---|
| Contact book | Private to each user. List and delete. A contact is not an account. | `ContactService` |
| Contact import | CSV (with or without a header; Google and Outlook column names; quoted fields; `;` separators) and vCard. At most 1 MB and 2,000 entries. Duplicates and invalid entries are reported. Valid entries are saved in one transaction. | `ContactFiles`, `ContactService.importFile` |
| Contact suggestions | Under every recipient phone field (Send Money, shared send, invite member, gift recipient). Choosing a contact only fills in the number. | `ContactSuggestions` |
| Appearance | System (default), Light or Dark. Saved per computer with Java `Preferences`. A sidebar on wide windows and a bottom bar on narrow ones. | `ThemeSettings`, `SystemTheme`, `AppShell` |
| Pending indicators | A Home reminder and the Wallets sections for incoming invitations and payment requests | `DashboardView`, `WalletsView` |

**Not implemented in the original, and kept out of scope:** business accounts (only the "Coming
soon" notice exists), PIN recovery, real payments, notifications, camera QR scanning, closing or
editing shared wallets, expense categories, billing periods and due dates, refunds, and history paging
beyond 100 rows.

---

## 2. Proposed architecture

```
 Browser (HTML + CSS + vanilla JS modules)
   │  fetch('/api/...')  JSON · session cookie (HttpOnly) · CSRF header
   ▼
 Spring Boot (one process, http://localhost:8080)
   ├─ static/            index.html, style.css, js/*.js   (served as-is, no build step)
   ├─ security/          Spring Security: session login, CSRF, 401/403 as JSON, rate limits
   ├─ controllers/       thin REST controllers: read the JSON, get the user from the session,
   │                     call one service method, return JSON
   ├─ services/          business rules + explicit SQL (Connection / PreparedStatement / ResultSet)
   │                     every money operation = one manual JDBC transaction
   ├─ db/                Database (wraps the Spring-managed DataSource), SchemaMigrator
   ▼
 MySQL 8  (database lamma_web; tests use lamma_web_test)
```

**Design rules**

1. **Services stay as they are.** The original services already take the acting user's id as their
   first argument and check ownership and membership in SQL. Controllers pass the id from the
   server-side session, never from the request body. This is what keeps one user out of another
   user's data.
2. **One way to manage transactions.** Every service keeps its explicit
   `conn.setAutoCommit(false)` / `commit()` / `rollback()` block and its isolation level. **There is
   no `@Transactional` and no `JdbcTemplate`**, so Spring never opens a second transaction boundary.
   Spring only supplies the connection pool (HikariCP), which restores auto-commit and the isolation
   level when a connection is returned to the pool.
3. **No new layers.** No repositories, interfaces, mappers or DTO-per-entity. Request bodies are
   small `record`s declared inside the controller that uses them. Responses reuse the services'
   existing records (`WalletTransaction`, `ExpenseDetails`, …), which hold no PINs or hashes.
4. **Constructor injection.** Services become `@Service` beans that receive `Database`, `Clock` and
   `PinHasher` through their constructors. Tests can still build them with `new`, so the existing
   integration tests port with almost no change.

---

## 3. Directory and file structure

```
Lamma-SpringBoot-FinalVersion/
├── pom.xml
├── README.md                          how it works, setup, run, demo, architecture diagram
├── MIGRATION_PLAN.md                  this document (kept as the decision record)
├── .gitignore
├── config/
│   └── application-local.properties.example   copy to application-local.properties (git-ignored)
├── database/
│   ├── create_database.sql            admin setup: lamma_web, lamma_web_test, app user
│   └── demo_data.sql                  fictional demo users, wallets and transactions
└── src/
    ├── main/
    │   ├── java/com/lamma/
    │   │   ├── LammaApplication.java          main(), runs pending migrations at startup
    │   │   ├── db/
    │   │   │   ├── Database.java              DataSource wrapper, readable connection errors
    │   │   │   ├── DatabaseException.java
    │   │   │   └── SchemaMigrator.java        unchanged algorithm, same schema_version table
    │   │   ├── security/
    │   │   │   ├── SecurityConfig.java        filter chain, CSRF, session, JSON 401/403, headers
    │   │   │   └── RateLimiter.java           in-memory sliding window per IP or user
    │   │   ├── models/
    │   │   │   ├── CurrentUser.java           (was AuthenticatedUser) the session principal
    │   │   │   ├── WalletTransaction.java     one ledger row (shared by every money service)
    │   │   │   ├── MemberRole.java            OWNER / SPENDER / CONTRIBUTOR + permissions
    │   │   │   └── ValidationException.java   user-correctable problem + HTTP status
    │   │   ├── services/
    │   │   │   ├── AuthService.java           registration, sign-in, lockout, account settings
    │   │   │   ├── PinHasher.java             PBKDF2 (+ PIN format rule from Pins)
    │   │   │   ├── PhoneNumbers.java          normalisation and formatting
    │   │   │   ├── Money.java                 (Amounts + Money) amount parsing, limits, formatting
    │   │   │   ├── Ledger.java                (LedgerTransfers + TransactionRecords) lock order, two-row transfer, row read/insert
    │   │   │   ├── WalletService.java         (WalletService + TopUpService) personal wallet, history, top-ups
    │   │   │   ├── TransferService.java       personal Send Money, recipient lookup
    │   │   │   ├── CardService.java           (PaymentCardService + CardValidator + card records)
    │   │   │   ├── ContactService.java        (ContactService + ContactFiles) contacts and import
    │   │   │   ├── SharedWalletService.java   create, list, details, gift recipient
    │   │   │   ├── MembershipService.java     invitations, codes + QR SVG, join requests, roles, leave
    │   │   │   ├── SharedFundsService.java    contribute, withdraw, send, shared history
    │   │   │   ├── ExpenseService.java        expenses, splits, payment requests
    │   │   │   └── GiftService.java           gift preview, delivery, completed gifts
    │   │   └── controllers/
    │   │       ├── AuthController.java        /api/auth/**
    │   │       ├── AccountController.java     /api/account/**, /api/contacts/**, /api/cards/**
    │   │       ├── WalletController.java      /api/home, /api/wallet/**, /api/transfers
    │   │       ├── SharedWalletController.java /api/shared-wallets/**, /api/invitations/**, /api/join/**
    │   │       ├── ExpenseController.java     /api/expenses/**, /api/payment-requests/**
    │   │       └── ApiErrors.java             @RestControllerAdvice: one JSON error format
    │   └── resources/
    │       ├── application.properties         defaults + ${ENV} placeholders, no secrets
    │       ├── db/migration/V001…V011__*.sql  copied byte-for-byte from the original
    │       └── static/
    │           ├── index.html                 shell, every screen as a <section>, <template>s, <dialog>s
    │           ├── style.css                  tokens, light/dark, layout, components
    │           ├── assets/                    logo.svg, favicon.svg, icons.svg (sprite), optional font
    │           └── js/
    │               ├── app.js                 start-up, hash router, shell, theme, dialogs, toasts, formatting, shared renderers
    │               ├── api.js                 fetch wrapper: JSON, CSRF header, errors, 401 → sign-in
    │               ├── auth.js                sign in (phone → PIN boxes), sign up, forgot PIN, sign out
    │               ├── wallets.js             Home, personal history, shared wallet list/create/details, members, invitations, join, QR
    │               ├── payments.js            every money-moving flow: top-ups, Send Money, contribute, withdraw, shared send, gift delivery
    │               ├── expenses.js            create/split, details, pay/decline, revise, cancel, my requests
    │               └── profile.js             account settings, PIN change, appearance, contacts, saved cards
    └── test/java/com/lamma/                   see §9 (unit, MySQL integration, MockMvc API tests)
```

### Estimated production file count

Tests, migrations and static assets (images and fonts) are not counted.

| Functional area | Files | Original |
|---|---:|---:|
| Bootstrap | 1 | 1 (`LammaApp`) |
| Database access | 3 | 6 |
| Security and sessions | 2 | 1 (`UserSession`) |
| Models | 4 | 9 (records, enums, exceptions spread across packages) |
| Business services with SQL | 14 | 31 |
| REST controllers and error handling | 6 | 0 |
| **Java subtotal** | **30** | **48 non-UI + 41 JavaFX UI = 89** |
| Frontend (`index.html`, `style.css`, 7 JS modules) | 9 | 41 Java UI + 3 CSS (already counted) |
| Configuration (`pom.xml`, `application.properties`) | 2 | 2 (`pom.xml`, `database.properties.example`) |
| **Total** | **≈ 41** | **≈ 95** |

Expected sizes: most Java files 80–450 lines. `ExpenseService` stays at about 900 lines because it is
one cohesive domain. JS modules 250–600 lines each, `index.html` about 700, `style.css` about 900.

### Why this structure

- **Every feature has one obvious home.** Rules and SQL are in `services/<Feature>Service.java`, the
  URL is in the matching controller, and the screen is in the matching `js/*.js` module plus its
  `<section>` in `index.html`. The README will have a feature → file table.
- **Merges only where the classes already belong together.** Each merge (shown in brackets above)
  combines classes that are always used together and are small on their own. Records such as
  `SavedCard`, `PersonalWallet` and `SharedWallet.Summary` become nested records of the service
  that owns them.
- **Large domains stay split.** Membership (640 lines), shared funds (430) and expenses (900) each
  have their own concurrency rules. One "SharedWalletService" of over 2,000 lines would be harder
  to explain than four focused files.
- **Layer packages, as the brief suggests.** Package-private helpers (`Ledger`) remain package-private
  because every service is in `services/`.

### Further reductions, and why they are not proposed

| Option | Saves | Reason not proposed |
|---|---:|---|
| Merge `TransferService` into `WalletService` | 1 | `WalletService` would grow to about 500 lines and mix reads with money movement. Worth doing if a lower file count matters more. |
| Merge `GiftService` into `SharedFundsService` | 1 | Possible (both are shared-wallet money), but gift delivery has its own blocking rules and locking story. |
| Fold `PinHasher` and `PhoneNumbers` into `AuthService` | 2 | Both are used outside sign-in (transfers, contacts, membership) and have focused unit tests. |
| Merge `expenses.js` into `wallets.js` | 1 | `wallets.js` would exceed 1,000 lines. |
| A shared `Database.inTransaction(...)` helper | 0 files, about 300 lines | Recommended in Phase 6 **only** where the behaviour is identical. `AuthService` deliberately commits on a wrong PIN, so it keeps its own block. |

---

## 4. What happens to each existing file

**Retain** = copied, adapted only for injection and the new package. **Consolidate** = merged into
the named file. **Adapt** = logic kept, interface changed. **Replace** = rewritten for the web.
**Remove** = desktop-only.

### Build, database and configuration

| Original | Action | Notes |
|---|---|---|
| `pom.xml` | Replace | Spring Boot parent. Add `spring-boot-starter-web`, `-security` and `-jdbc` (DataSource + HikariCP only), plus `mysql-connector-j` and `zxing core`. Tests: `spring-boot-starter-test` and `spring-security-test`. Remove JavaFX and the javafx/exec plugins. |
| `src/main/resources/db/migration/V001…V011` | **Retain, byte-identical** | A checksum comparison in Phase 1 proves they are unchanged |
| `database/create_database.sql` | Adapt | Creates `lamma_web` and `lamma_web_test` (separate from the JavaFX `lamma` database). Grants the same privilege set. Still uses a placeholder password. |
| `config/database.properties.example` | Replace | `config/application-local.properties.example` (Spring properties), or the environment variables `LAMMA_DB_URL`, `LAMMA_DB_USER` and `LAMMA_DB_PASSWORD` |
| `.gitignore` | Adapt | Ignores `config/application-local.properties` instead |
| `README.md`, `ALPHA2_REPORT.md`, `IMPLEMENTATION_REPORT.md`, `SHARED_WALLETS_REPORT.md` | Replace | One concise README. Decisions live in this plan. The original reports stay in the original repository. |

### `com.lamma.db`

| Original | Action | Target |
|---|---|---|
| `Database` | Adapt | `db/Database`: `getConnection()` from the injected `DataSource`. Keeps the readable error messages (access denied, unknown database, server down). |
| `DatabaseException` | Retain | `db/DatabaseException` |
| `SchemaMigrator` | Retain | `db/SchemaMigrator`, run once at startup by `LammaApplication`. Same `schema_version` table, so the original database tooling stays compatible. |
| `DatabaseConfig` | Remove | Spring `spring.datasource.*` properties replace it |
| `DatabaseStatus`, `DatabaseSetup` | Remove | Startup migration logs the same one-line summary. A failure stops startup with the readable message. |

### `com.lamma.auth`

| Original | Action | Target |
|---|---|---|
| `AuthenticationService`, `RegistrationService`, `AccountService` | Consolidate | `services/AuthService`. The SQL, lockout and transaction blocks are unchanged. The per-process lookup limiter moves to `security/RateLimiter`, keyed by client (see §7). |
| `PinHasher` + `Pins` | Consolidate | `services/PinHasher` (`Pins.isValidFormat` becomes a static method). The iteration count is configurable so tests run fast. |
| `PhoneNumbers` | Retain | `services/PhoneNumbers` |
| `AuthenticatedUser` | Adapt | `models/CurrentUser`, stored in the Spring Security context |
| `AuthenticationException` | Consolidate | `ValidationException` with status 401 |
| `ValidationException` | Adapt | `models/ValidationException` gains an HTTP status (400 by default; 401, 403, 404 and 409 where the service already uses a distinct message) |
| `UserSession` | Replace | `HttpSession` + Spring Security. Its "is this result still current" guard isn't needed on the server; the frontend ignores responses for a screen that is no longer shown. |

### `com.lamma.wallet`

| Original | Action | Target |
|---|---|---|
| `Amounts` + `Money` | Consolidate | `services/Money`. Drop the alias constants (`MAX_CASH_TOP_UP`, `checkCashTopUp`). |
| `LedgerTransfers` + `TransactionRecords` | Consolidate | `services/Ledger` |
| `WalletService` + `TopUpService` + `PersonalWallet` | Consolidate | `services/WalletService` |
| `TransferService` | Adapt | `services/TransferService`. Uses `Ledger.lockAscending` and `Ledger.post` instead of its own copy of the same steps (same SQL, same lock order, same rows). The existing rollback and concurrency tests guard this change. |
| `SharedWalletService` + `SharedWallet` | Consolidate | `services/SharedWalletService` (with nested records) |
| `SharedWalletMembershipService` + `InvitationCodes` | Consolidate | `services/MembershipService`, plus an SVG QR method (from the UI's `QrCodes`) |
| `SharedWalletFundsService` | Retain | `services/SharedFundsService` |
| `ExpenseService` | Retain | `services/ExpenseService` |
| `GiftDeliveryService` | Retain | `services/GiftService` |
| `WalletTransaction` | Adapt | `models/WalletTransaction`. One canonical constructor instead of four overloads. `createdAt` is sent to the browser as UTC ISO-8601. |
| `MemberRole` | Retain | `models/MemberRole` |

### `com.lamma.cards` and `com.lamma.contacts`

| Original | Action | Target |
|---|---|---|
| `PaymentCardService`, `CardValidator`, `CardBrand`, `CardMetadata`, `SavedCard` | Consolidate | `services/CardService` (the brand enum and records nested) |
| `ContactService`, `ContactFiles` | Consolidate | `services/ContactService` (parsing as a static section). `search` is unused today; the frontend filters the user's list in memory. |

### JavaFX UI (`com.lamma.ui`, 41 files) and CSS

| Original | Action | Target |
|---|---|---|
| `LammaApp`, `AppNavigator`, `AppShell`, `Screens`, `BackgroundWork`, `Icons`, `SystemTheme`, `ThemeSettings` | Replace | `app.js` (router, shell, theme with `light-dark()` + `localStorage`), `assets/icons.svg`. The navigation is redesigned (§8). |
| `StartupView`, `SignInView`, `PinEntryView`, `PinInput`, `SignUpChoiceView`, `PersonalSignUpView` | Replace | `auth.js` + `index.html` sections |
| `DashboardView`, `WalletsView`, `WalletDetailView`, `SharedWalletDetailView`, `SharedWalletHistoryView`, `CreateSharedWalletView`, `InviteMemberView`, `JoinWalletView`, `QrInviteView`, `ActivityRows`, `TransactionLabels` | Replace | `wallets.js` (the transaction labels move to `app.js` because both wallets and payments render rows) |
| `ReceiveView`, `CashTopUpView`, `CardTopUpView`, `CardForm`, `SendMoneyView`, `SharedTransferView`, `GiftDeliveryView`, `PaymentActions` | Replace | `payments.js` |
| `CreateExpenseView`, `ExpenseDetailView`, `ReviseExpenseView` | Replace | `expenses.js` |
| `ProfileView`, `AccountSettingsView`, `ContactsView`, `ContactSuggestions`, `PaymentMethodsView`, `AddCardView` | Replace | `profile.js`. Contact suggestions use a native `<datalist>`. |
| `QrCodes` | Adapt | Server-side SVG in `MembershipService` |
| `lamma.css`, `theme-light.css`, `theme-dark.css` | Replace | `style.css`, a new web-native design (see §8). Only the brand (name, blue accent) carries over. |

### Tests (59 classes in the original)

| Original | Action |
|---|---|
| 40 unit and MySQL integration tests (`auth`, `cards`, `contacts`, `db`, `wallet`) | **Retain and adapt**: the same assertions, against `lamma_web_test`, constructing services with a test `Database`. Per-feature schema tests may be grouped into fewer classes, keeping every assertion. |
| `testsupport/TestDatabase` | Adapt: builds a small `DataSource`, keeps the "name must end in `_test`" guard and the skip when the variables are unset |
| `DatabaseConfigTest` | Remove (the class is gone) |
| 19 JavaFX UI tests (`ui/*`) | Replace with MockMvc API tests (sessions, CSRF, authorisation, flows) and a scripted two-browser manual checklist. `QrCodesTest` → QR SVG unit test. `TransactionLabelsTest` → covered by the JS labels and the manual checklist. |

---

## 5. REST API

**Conventions**

- All endpoints are under `/api` and use JSON. Amounts are sent as strings (`"25.50"`) and parsed
  with the existing `Money.parse` (no floating point). Times are UTC ISO-8601.
- The acting user always comes from the session. Every write needs the CSRF header.
- Money-moving requests carry a `requestId` (a UUID from `crypto.randomUUID()`, created when the
  review step opens and reused on retry). The server checks the format.
- Success returns `200` with the resource or the result record.
- Errors return `{"error": "Readable sentence.", "problems": ["…"]}`:
  - `400` validation problem or business rule
  - `401` not signed in, or wrong credentials
  - `403` CSRF failure, or a role not permitted
  - `404` not available (also used for resources you're not a member of)
  - `409` conflict, such as a request id reused or a balance that changed
  - `429` rate limited
  - `503` database unavailable
  - `500` generic message only
- SQL, stack traces and connection details never reach the response. They are logged on the server.

### Auth and account (`AuthController`, `AccountController`)

| Method and path | Purpose | Service |
|---|---|---|
| `GET /api/auth/me` | Current user, or 401 (also issues the CSRF cookie) | — |
| `POST /api/auth/lookup` `{phone}` | Step 1: returns the normalised phone number, or "no account" (rate limited) | `AuthService.findAccount` |
| `POST /api/auth/login` `{phone, pin}` | Step 2: starts the session with a new session id | `signIn` |
| `POST /api/auth/register` `{firstName, lastName, phone, pin, confirmPin}` | Creates the user and personal wallet | `registerPersonal` |
| `POST /api/auth/logout` | Invalidates the session | — |
| `PUT /api/account/name` · `PUT /api/account/phone` · `PUT /api/account/pin` | Account settings. The session principal is refreshed after a change. | `updateName`, `changePhone`, `changePin` |
| `GET /api/contacts` · `POST /api/contacts/import` `{fileName, content}` · `DELETE /api/contacts/{id}` | Contacts (the browser reads the file with `FileReader`; at most 1 MB) | `ContactService` |
| `GET /api/cards` · `POST /api/cards` · `PATCH /api/cards/{id}` · `DELETE /api/cards/{id}` | Payment methods | `CardService` |

### Personal wallet (`WalletController`)

| Method and path | Purpose | Service |
|---|---|---|
| `GET /api/home` | Balance, 6 recent transactions, pending invitation and payment request counts | `WalletService`, `MembershipService`, `ExpenseService` |
| `GET /api/wallet/transactions` | Up to 100 newest transactions | `loadRecentTransactions` |
| `POST /api/wallet/top-ups/cash` `{amount, requestId}` | Cash top-up | `cashTopUp` |
| `POST /api/wallet/top-ups/card` `{amount, requestId, cardId}` or `{…, newCard}` | Card top-up. The new card's number and CVV are validated and then discarded; they are never stored or logged. | `savedCardTopUp`, `newCardTopUp` |
| `POST /api/recipients/lookup` `{phone}` | Find a Send Money recipient (rate limited per user) | `TransferService.findRecipient` |
| `POST /api/transfers` `{recipientUserId, amount, requestId}` | Send Money | `TransferService.send` |

### Shared wallets, membership and gifts (`SharedWalletController`)

| Method and path | Purpose |
|---|---|
| `GET /api/shared-wallets` · `POST /api/shared-wallets` | List (active and completed) · create (optionally `giftRecipientUserId`) |
| `POST /api/shared-wallets/gift-recipients/lookup` | Find a gift recipient |
| `GET /api/shared-wallets/{id}` | Details, members, my role, both balances (`details` + `overview`) |
| `GET /api/shared-wallets/{id}/transactions` | Shared history |
| `POST /api/shared-wallets/{id}/contributions` · `/withdrawals` · `/transfers` | Money in and out (`requestId` required) |
| `POST /api/shared-wallets/{id}/recipients/lookup` | Find a recipient for a shared send (Owner or Spender) |
| `GET` / `POST /api/shared-wallets/{id}/invitations` | Owner: pending invitations · invite by phone |
| `DELETE /api/invitations/{id}` | Owner cancels an invitation |
| `GET /api/invitations` · `POST /api/invitations/{id}/accept` · `/decline` | Invitations addressed to me |
| `GET` / `POST` / `DELETE /api/shared-wallets/{id}/invite-code` | Current code · new code · turn off (Owner) |
| `GET /api/shared-wallets/{id}/invite-code/qr.svg` | QR image (Owner) |
| `POST /api/join/preview` · `POST /api/join` `{code}` | Preview a code · ask to join |
| `GET /api/shared-wallets/{id}/join-requests` · `POST /api/join-requests/{id}/approve` · `/reject` | Owner decides on join requests |
| `PUT /api/shared-wallets/{id}/members/{userId}/role` · `DELETE …/members/{userId}` · `POST …/leave` | Roles, removal, leaving |
| `GET /api/shared-wallets/{id}/gift` · `POST /api/shared-wallets/{id}/gift/delivery` `{confirmedAmount}` | Gift preview or delivery details · deliver |

### Expenses (`ExpenseController`)

| Method and path | Purpose |
|---|---|
| `GET` / `POST /api/shared-wallets/{id}/expenses` | List · create (split, collection, participants, custom shares) |
| `GET /api/expenses/{id}` | Details, shares, request history, `canManage` |
| `POST /api/expenses/{id}/revision` `{amounts: {userId: "12.50"}}` · `POST /api/expenses/{id}/cancel` | Revise · cancel |
| `GET /api/payment-requests` · `POST /api/payment-requests/{id}/pay` · `/decline` | My pending requests · pay (idempotent through `expense-request-<id>`) · decline |

That is about 55 endpoints in 5 controllers. Each handler is 3–8 lines.

---

## 6. Database and JDBC

- **Schema.** V001–V011 are copied unchanged, and the same `SchemaMigrator` applies them to a new
  database, `lamma_web`. **No schema change is planned.** If one becomes necessary, it will be added
  as `V012__….sql` with a README note, and V001–V011 stay untouched. Sessions are kept in memory
  (no Spring Session JDBC), so they need no tables.
- **Connection management.** `spring-boot-starter-jdbc` provides a HikariCP `DataSource` configured from
  `spring.datasource.*`. `db/Database` wraps it and keeps the readable connection-failure messages.
  Services call `database.getConnection()` inside try-with-resources, exactly as they do now.
- **Transactions.** Every service keeps its manual `setAutoCommit(false)`, commit and rollback
  blocks and its explicit `READ COMMITTED` isolation on money paths. Rule: **no `@Transactional`
  anywhere.** HikariCP resets auto-commit and isolation when a connection is returned, so one
  request's settings never reach the next.
- **Preserved guarantees** (all in the retained service code):
  - Row locks: `SELECT … FOR UPDATE` on wallets, and `FOR SHARE` on membership rows.
  - Locking order: wallets in ascending `wallet_id` order; then the `shared_wallets` row (membership
    changes); then `expenses`, then `payment_requests`.
  - Insufficient funds and balance limits are re-checked while the locks are held.
  - Idempotency through `wallet_transactions.request_id UNIQUE`. Expense and gift ids are
    deterministic.
  - "One open request per payer per expense" and "one pending invitation or request" through
    generated-column UNIQUE indexes.
  - Database CHECK constraints keep balances non-negative and completed gifts at a zero balance.
  - A failure at any step rolls back the whole operation.
- **Concurrency is now real.** The desktop app had one user per process. The web app serves many
  sessions on parallel threads with a pool of 10 connections. The locking design was already
  written for concurrent clients (each desktop instance was a separate client of one MySQL), and the
  original tests already run parallel transfers. Phase 3 adds an API-level test that sends the same
  `requestId` twice in parallel, and opposite A→B and B→A transfers together.
- **Times.** They are stored as UTC `DATETIME` (unchanged). The JSON layer turns a `LocalDateTime` into
  an `Instant` with a `Z` suffix, and the browser shows local time.
- **Demo data.** `database/demo_data.sql` holds fictional users with PIN `123456` (precomputed PBKDF2
  hashes), personal and shared wallets, a gift wallet, an open expense, an invitation and some
  history. Every `balance` equals its rows' `balance_after`. A test checks that the script loads and
  the ledgers add up. Loading it is optional and documented. It is never loaded automatically.
- **Separate test database.** `lamma_web_test`. The integration tests keep the existing safety rule:
  they refuse to wipe a database whose name doesn't end in `_test`, and they are reported as skipped
  (not passed) when `LAMMA_TEST_DB_*` is not set.

---

## 7. Authentication and security

| Concern | Implementation |
|---|---|
| Login flow | `AuthController` calls the existing `AuthService` (phone, then PIN, with the lockout). On success it calls `request.changeSessionId()` (protection against session fixation), puts a `UsernamePasswordAuthenticationToken(CurrentUser)` in a new `SecurityContext` and saves it with `HttpSessionSecurityContextRepository`. No Spring form login, no JWT, no `UserDetailsService`. |
| Session cookie | `JSESSIONID` with `HttpOnly` and `SameSite=Lax`; `Secure` once HTTPS is used. Timeout 30 minutes. Logout invalidates the session and clears the cookie. Each browser or private window has its own independent session. |
| CSRF | Spring Security's cookie token (`XSRF-TOKEN`, readable by JS) with the `X-XSRF-TOKEN` header, using the SPA configuration recommended for that Spring Security version. `api.js` adds the header to every write. Login and register are protected too (the token is issued by `GET /api/auth/me`). |
| Authorisation | `/api/**` needs a session, except `auth/me`, `auth/lookup`, `auth/login` and `auth/register`. Unauthenticated requests get a JSON 401 (no redirect). Resource authorisation stays in the services' SQL (`user_id = ?` and membership or role checks under lock), which is already tested against direct calls by outsiders, Contributors, removed members and invitees. |
| Rate limiting | `RateLimiter`: an in-memory sliding window per key. Phone lookups at sign-in: 10 per minute per IP. Login: 20 per minute per IP, on top of the per-account lockout. Registration: 5 per minute per IP. Recipient, gift and invite lookups: 30 per minute per user. Exceeding a limit returns `429`. This replaces the original **process-wide** counter, which in a web app would let one client block sign-in for everyone. |
| Validation | Server-side only counts. The existing service validation is kept, and the controllers also enforce request size, string lengths, id formats and the UUID format of `requestId`. |
| Information exposure | Responses never include `pin_hash`, failed-attempt counts, SQL, stack traces or credentials. `server.error.include-stacktrace=never`. No logging of request bodies (they contain PINs and card numbers). |
| Headers | Spring Security defaults (no-sniff, `X-Frame-Options: DENY`, no-cache on the API) plus `Content-Security-Policy: default-src 'self'; img-src 'self' data:; object-src 'none'; frame-ancestors 'none'`. This also enforces "no inline scripts or styles". |
| XSS | The frontend writes user data only with `textContent` and template cloning. `innerHTML` is never used with data. |
| Network exposure | `server.address=127.0.0.1` by default, so the demo isn't reachable from the local network. It can be changed in the properties. |
| Cards | Number and CVV are validated in memory and dropped. Only metadata is stored (database CHECKs unchanged). The README states that only test card numbers such as 4242 4242 4242 4242 may be used. |

---

## 8. Frontend organisation and design direction

### Organisation

- **One `index.html`.** It holds the signed-out screens (sign in, PIN, sign up) and the signed-in shell
  (top tabs on desktop, bottom tab bar on phones: Home, Wallets, Activity, Profile; see below). Each screen is a
  `<section data-screen="…">`; one is visible at a time. Repeated markup (transaction row, wallet
  card, member row, request row, share row) is a `<template>`. Confirmations use native `<dialog>`.
- **Hash routing** in `app.js` (`#/home`, `#/wallets/12`, `#/expenses/7`, `#/join/CODE`). The back
  button works, and there is no server routing. Detail views open as drawers (`<dialog>`) over their list.
- **Native ES modules** (`<script type="module">`): each feature module exports `init()` and its screen
  renderers, and `app.js` imports them. There is no state library. Each screen fetches what it shows
  when opened, as the desktop app did.
- **One confirmation pattern** for every money flow (`payments.js`): amount → review `<dialog>` (what, from,
  to, balance after, "simulated") → confirm (button disabled while sending, same `requestId` on retry)
  → success. Loading, empty, error-with-retry and success states are shared helpers in `app.js`.
- **Accessibility.** Real `<button>`, `<label>` and `<form>` elements, visible focus rings, `aria-live`
  for messages, keyboard-operable PIN boxes, sufficient colour contrast, and
  `prefers-reduced-motion` respected.

### Design direction: a web-native LAMMA

The JavaFX look is **not** the reference. JavaFX shaped the original UI: one screen replaced
another, button tiles behaved like stacked controls, there was a fixed sidebar or bottom bar, and
text wrapped awkwardly inside buttons. The web version is designed from scratch around what HTML,
CSS and vanilla JS do well, and around what they make hard without a framework. Only the brand
stays: the LAMMA name, a blue accent and the financial vocabulary (wallets, roles, requests).

**Constraints this design accepts (no framework, no build step):**

- There is no component library and no virtual DOM. Every screen must be static markup that JS
  **fills in** (`textContent`, `hidden`, `<template>` clones), not markup that JS generates. So the
  layout is mostly **static HTML that CSS arranges**, and JS only toggles state attributes
  (`data-state="loading|empty|error|ready"`, `aria-current`, `[open]`).
- There is no CSS preprocessor, so all the design is in custom properties and a few utility classes.
  Native CSS nesting and `color-mix()` are used where supported by current evergreen browsers.
- There is no icon font or library: a single inline `icons.svg` sprite (`<use href="#i-send">`).

**What the design leans on instead:**

| Web capability | How LAMMA uses it | Replaces (JavaFX-era) |
|---|---|---|
| Native `<dialog>` (modal, focus trap and Esc built in) | Every review and confirmation of money movement, the "Save this card?" prompt, removing a member, cancelling an expense | Full-screen review pages and Back buttons |
| A responsive grid + `clamp()` sizing, `@container` queries for cards | One fluid layout from 360 px to wide desktops. Wallet cards and rows adapt to their container, not the window. | Two fixed nav modes with a breakpoint "dead zone" |
| A top bar with tabs on desktop and a native-feeling bottom tab bar on phones (pure CSS, the same `<nav>` element) | Home · Wallets · Activity · Profile | A sidebar + bottom bar built twice in Java |
| `<details>`/`<summary>` | Expense request history, member management, invitation-code panel, card form "Use a new card" | Separate sub-screens |
| A side panel (drawer) as a `<dialog>` on wide screens, full sheet on phones | Shared wallet details open beside the wallet list, so you keep context | Navigating away to a detail page |
| `<input inputmode="decimal">`, `autocomplete`, `<datalist>` | Amount keypad on mobile, browser autofill for names and phone numbers, contact suggestions with no custom dropdown | Custom suggestion popups |
| One `<input inputmode="numeric" autocomplete="one-time-code" maxlength="6">` styled as six boxes with CSS | PIN entry that supports paste, autofill and screen readers for free | Six separate JavaFX text fields with key handling |
| `:has()`, `:user-invalid`, `[aria-invalid]` | Inline field errors and states styled without JS | Code-driven error styling |
| `light-dark()` + `color-scheme` + `prefers-color-scheme` | System, Light and Dark with only colour tokens swapped; native form controls and scrollbars follow automatically | Two theme stylesheets plus OS detection code |
| `prefers-reduced-motion`; View Transitions only as an optional enhancement | Short fades and slides between screens; none when reduced motion is set | — |
| `Intl.NumberFormat` / `Intl.DateTimeFormat` / `Intl.RelativeTimeFormat` | Currency, local times, "Today / Yesterday" day groups with no date library | Java formatting classes |
| Skeleton placeholders built from the same templates | Loading states that keep the layout from jumping | Spinners and "Loading…" labels |

**Visual language:**

- **Calm fintech, not a dashboard.** A light off-white canvas (dark: near-black blue-grey), one
  content column (max about 1100 px), generous whitespace, and no admin-style tables or chart widgets.
- **A balance-first Home.** The balance is the largest element: large tabular figures with smaller,
  muted cents. Directly below it are two primary actions (Add money, Send) and a compact "Needs your
  attention" strip that appears only when invitations or payment requests are pending (the pending
  indicator). Then recent activity.
- **Wallets as cards.** Personal and shared wallets are shown as a horizontally scrollable row of cards
  on mobile (CSS `scroll-snap`) and a grid on desktop. Each card shows the name, balance, a role chip
  and, if set, a thin target-progress bar. Gift wallets get a distinct accent edge and "Gift for …",
  and completed gifts appear muted with a "Delivered" stamp.
- **Readable money.** Activity is grouped by day under sticky day headers. Each row has an icon, a
  description on one line and its context on a second line, and a right-aligned amount: credits in
  green with "+", debits in the neutral text colour with "−". The transfer reference is shown in
  monospace when the row is expanded.
- **Clear confirmations.** Each review dialog has a "From → To" summary, the amount, the balance after,
  a "Simulated money, no real payment" note and one primary button that names the action ("Send
  $25.00 to Rami"). It shows a spinner while sending and a check state on success.
- **Expenses made visible.** The split is shown as a stacked bar (paid, pending, declined, covered).
  Equal or custom splitting uses a live "remaining to allocate" counter that turns green at $0.00.
- **Palette.** Neutral greys plus **one** accent (LAMMA blue, tuned for AA contrast in both themes),
  green only for money in and success, amber for pending and red only for errors and destructive
  actions. No gradients except an optional, very subtle one on the balance card.
- **Typography.** The system UI font stack (fast, native, no download), `font-variant-numeric:
  tabular-nums` for all amounts, and a monospace stack for codes and references. A modular type
  scale through `clamp()`. Headings are restrained (largest about 28 px, except the balance).
- **Shape and depth.** Radius of 10 px for controls and 16 px for cards. Borders rather than shadows,
  with shadows only on dialogs, drawers and the floating bottom bar. Spacing on a 4-px scale.
- **Tokens.** All colours, spacing, radii, type sizes, z-indexes and durations are CSS custom properties
  at the top of `style.css`. Themes swap only the colour tokens. The theme choice is stored in
  `localStorage`; "System" is the default.

**Navigation (adapted for the web):** four destinations (**Home, Wallets, Activity, Profile**), with
hash URLs for every screen and drawer, so the browser's Back button, refresh and bookmarks work.
Saved cards move under Profile → Payment methods, and the full personal history gets its own
"Activity" tab. Both features are unchanged; only their place in the navigation moves, because a web
app benefits more from a top-level history than from a top-level cards page.

---

## 9. Implementation phases and acceptance criteria

Each phase ends with a commit on the development branch, a test run reported as **passed, failed or
skipped** (no skipped test is ever reported as passed), and a short note in the README if behaviour
changed.

| Phase | Scope | Acceptance criteria |
|---|---|---|
| **1. Foundation** | `pom.xml`, `LammaApplication`, `application.properties`, `db/*`, migrations, `create_database.sql`, the move of all services into `services/` (consolidated as in §4), the `TestDatabase` port, `ApiErrors`, a static placeholder page with `api.js` | `mvn spring-boot:run` starts on port 8080 against a fresh `lamma_web` and logs "schema version 11". The migration files are byte-identical to the original (checksums listed). All ported unit tests pass. All ported MySQL integration tests pass against `lamma_web_test`, or are reported as skipped. No `@Transactional` or ORM on the classpath. |
| **2. Authentication and shell** | `SecurityConfig`, `RateLimiter`, `AuthController`, `AccountController` (account part), `index.html` shell, `style.css` tokens and themes, `app.js`, `auth.js` | Register → sign in (two-step, PIN boxes, paste) → sign out works in the browser. Lockout after 5 wrong PINs. MockMvc tests: 401 without a session, 403 without CSRF, session id changes at login, logout invalidates, two sessions are independent, 429 after the limit. Light, Dark and System work. The layout is checked at 360 px, 768 px and 1280 px, by keyboard only, and with reduced motion. |
| **3. Personal wallet** | `WalletController`, cards endpoints, `wallets.js` (Home and history), `payments.js` (top-ups, Send Money), `profile.js` (Cards) | Cash and card top-ups, saving a card after a top-up, rename and remove, Send Money and history all work end to end. API tests: insufficient funds is refused with no rows written, a duplicate `requestId` moves money once, parallel opposite transfers produce no deadlock and correct totals, user A cannot read B's wallet or cards (404). |
| **4. Shared wallets** | `SharedWalletController` (wallets, membership, funds), the rest of `wallets.js`, shared flows in `payments.js` | Create (including a gift designation), invite / accept / decline / cancel, code + QR + join + approve / reject, role change, remove, leave, contribute / withdraw / send and shared history all work across **two browser sessions** (normal + private window). API tests: a Contributor can't withdraw (403), an outsider gets 404, a removed member loses access immediately. |
| **5. Expenses and gifts** | `ExpenseController`, `expenses.js`, gift endpoints, gift flow in `payments.js` | Equal and custom split, both collection methods, pay, decline, revise and cancel. My requests and the Home indicator. Gift preview blocked by unsettled expenses; delivery completes the wallet and Completed gifts shows it. API tests: double pay collects once, double delivery delivers once, a completed gift is read-only. |
| **6. Remaining features and verification** | Account settings UI, contacts import and suggestions, appearance, demo data, README, consolidation review (`Database.inTransaction` where identical), visual polish | Every row of the §1 inventory is checked in the browser and recorded in a parity table in the README (✅ verified / ❌ not). The full test suite runs. The demo script loads, and its ledger test passes. A final review finds no dead code, duplicated helpers, inline handlers or `innerHTML` with data. |

### Test layout (indicative)

- **Unit tests** (no database): phone numbers, PIN hashing, money, card validation, contact
  parsing, equal split, invitation codes, migration splitting, QR SVG, rate limiter.
- **MySQL integration tests** (ported; skipped without `LAMMA_TEST_DB_*`): every service, the
  schema constraints, rollback on injected failures (the existing `protected insert…` override hooks
  are kept for this), and the concurrency tests.
- **API tests** (MockMvc + the test database): auth and sessions, CSRF, authorisation across users,
  idempotency and duplicate submissions, error format, and the main flows per phase.
- **Manual two-browser checklist** in the README: each phase's flows in a normal and a private
  window, signed in as different users.

---

## 10. Risks, limitations and decisions needed

### Risks

| Risk | Mitigation |
|---|---|
| Consolidating services changes tested code | Merges are mechanical (moving code, no SQL edits). Each merge is followed by a run of the original tests. `TransferService` → `Ledger` is the only logic-level reuse, and it is guarded by its rollback and concurrency tests. |
| PBKDF2 at 600k iterations costs about 0.3 s of CPU per sign-in | Fine on a laptop; rate limits stop abuse. Tests use a low iteration count through a property. |
| Lockout as denial of service: anyone who knows a phone number can lock it for 5 minutes | Inherent to the original design. Documented, and limited by the per-IP rate limits. |
| Account enumeration: step 1 and recipient lookups reveal whether a number is registered (and the name, for recipients) | Accepted by the original design ("see who you're paying"). Rate-limited per client and per user instead of per process. |
| Spring Boot major version | Use the current Spring Boot release line that supports Java 21 (4.0.x at the time of writing; 3.5.x as a fallback). The exact CSRF API differs slightly between versions, so this is confirmed in Phase 1. |
| No end-to-end browser automation without Node | MockMvc covers the server side of sessions and flows. The browser side is covered by the scripted two-browser checklist. Optional: Playwright for Java (test scope only) if approved. |
| MySQL-only SQL (CHECK, generated columns, `FOR SHARE`) | Tests run on real MySQL only (no H2). Docker is not required. |

### Known limitations carried over

- History shows the newest 100 rows without paging.
- No PIN recovery, no notifications (indicators are read when a screen opens), no refunds or undo
  for expenses and gifts.
- Name changes show in past history, because names are read at display time.
- DDL migrations can't be rolled back halfway (MySQL commits each DDL statement).
- The theme is stored per browser, not per user.
- Sessions are in memory and lost on restart.
- Plain HTTP on localhost (no TLS) is acceptable for a local demo only.

### Existing defects and inconsistencies found in the original

1. **The lookup rate limit is per process.** Harmless on a desktop, but a shared denial of service
   in a web app. It becomes a per-client limit (see §7).
2. **The Send Money transfer steps are duplicated.** `TransferService` repeats the lock-and-post steps
   that `LedgerTransfers` already provides for every other kind of transfer.
3. **Overload and alias clutter.** `WalletTransaction` has 4 constructors, `SharedWallet.Summary` has 3,
   and `Amounts` has `MAX_CASH_TOP_UP` / `checkCashTopUp` aliases. Each service also has its own copy of
   the connection and transaction boilerplate.
4. **The README is out of date.** It says "Current state: Alpha 2 / P03", and its `wallets` table
   still shows `CHECK IN ('PERSONAL')` and `owner_user_id NOT NULL`. The code (schema v11) is used
   as the reference.
5. **Unused code.** `ContactService.search` is not used by any screen.
6. **Expiry is checked against two clocks.** The card form checks expiry against the local clock and
   the service against UTC, so they can disagree at a month boundary. On the web, only the server
   check is authoritative.

### Decisions needed before Phase 1

1. **Business sign-up.** Recommended: keep the "Coming soon" option on the sign-up choice for parity
   (it creates nothing), or remove it, because the brief rules out "fake buttons". **Recommendation:
   remove it** and mention in the README that business accounts are out of scope.
2. **QR content.** Keep `lamma://join/<code>` (parity), or encode the web link
   `http://localhost:8080/#/join/<code>`, which opens the join screen directly when scanned. The parser
   accepts both. **Recommendation: the web link.**
3. **Package layout.** Layer packages as above (recommended, matches the brief), or the original
   domain packages with a controller in each.
4. **Browser automation.** Manual two-browser checklist only (recommended, simplest), or add
   Playwright for Java in test scope.
5. **File-count trade-offs** in §3: accept the 30 Java files as proposed, or also merge
   `TransferService` → `WalletService` and `GiftService` → `SharedFundsService` (28).
6. **Web-native redesign** (§8): the navigation becomes Home · Wallets · Activity · Profile, and
   details open in drawers and dialogs instead of full-screen JavaFX-style pages. Every feature is
   kept; only where it sits changes. Confirm this, or keep Cards as a top-level tab.
