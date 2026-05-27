<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Trip Bill-Splitter — Product Spec

> A web app for **friends splitting expenses on a trip**. One person creates a
> trip, shares a link, and everyone logs what they spent. At the end, the app
> shows who owes whom — with the fewest possible transfers — and points people
> to their own payment apps to settle up.

---

## 1. Summary & positioning

| Dimension | Decision |
|-----------|----------|
| **Primary audience** | Friends on trips (days-to-weeks of shared spending) |
| **Model** | Ephemeral — a *trip* is a shareable container of expenses, no long-term accounts |
| **Platform** | Responsive web app (mobile browsers are the primary device in practice) |
| **Goal** | A real, shippable product |
| **Access** | Shareable link + name only; **no accounts at all** |
| **Editing** | Fully open / trust-based, backed by a change history |
| **Currency** | Multi-currency with automatic conversion (rate locked at entry) |
| **Settle-up** | Calculate balances + minimize transfers; pay outside the app |

**One-liner:** *Splitwise-grade splitting fairness, with zero sign-up friction, built for the lifespan of a single trip.*

The strategic bet: trips are short and social. The cost of making everyone create
an account is higher than the cost of trust-based, link-shared collaboration. We
lean all the way into "no accounts" and compensate with a transparent change log.

---

## 2. Core concepts

- **Trip** — the top-level container. Has a name, a *home currency*, a set of
  participants, and a list of expenses. Identified by an unguessable URL token
  (the link *is* the key).
- **Participant** — a person on the trip. Created by typing a name; no login.
  Has a display name and an auto-assigned color/avatar to disambiguate duplicates.
- **Expense** — something someone paid for. Has a description, amount, currency,
  one or more payers, a split, a category, and a date.
- **Split** — how an expense's cost is distributed across participants. Five
  supported methods (see §5).
- **Balance** — each participant's net position (total paid − total owed) in the
  home currency.
- **Settlement** — the minimized set of transfers that brings all balances to zero.

---

## 3. Key user flows

### 3.1 Create a trip
1. Landing page → "Start a trip."
2. Enter: trip name, home/base currency (defaults from locale, searchable list),
   optionally the creator's own name and a few participant names.
3. App generates a unique trip URL.
4. Creator is offered a low-friction safety net: **"Email this link to yourself"**
   (and copy-link / share-sheet) — because losing the link = losing access.

### 3.2 Join a trip
1. Open the shared link.
2. Prompt: *"Who are you?"* — pick an existing participant or add your name.
3. The chosen identity is remembered in local storage on that device (so the
   "who am I" prompt doesn't recur), but is **not** an authenticated account.

### 3.3 Add an expense
1. "Add expense."
2. Enter: description, amount + currency, date (defaults to today), category.
3. **Who paid** — one payer (default) or split across multiple payers with amounts.
4. **How to split** — choose a split method (§5) and the involved participants.
5. Save → everyone viewing the trip sees it appear live (§7).

### 3.4 Settle up
1. "Settle up" view shows each participant's net balance in the home currency.
2. Below that, the **minimized transfer list**: "Alice pays Bob $42.50", etc.
3. Each transfer offers a copy/share action and (future) a deep link to a
   payment app. No money moves through our app.

### 3.5 Review history
- An **activity log** lists every add/edit/delete with who (claimed name) and when,
  so a trust-based open model stays transparent and recoverable.

---

## 4. Currency & FX

- Every trip has one **home currency**. Balances and settlements are always
  expressed in it.
- Expenses can be logged in **any currency**.
- **Rate locked at entry:** when a foreign-currency expense is saved, the app
  fetches the live rate *at that moment* and stores both the original amount and
  the converted home-currency amount, plus the rate used and a timestamp.
  Rationale: reflects what things actually cost that day; later rate drift won't
  silently rewrite past expenses.
- **FX source:** an external rates API (candidates: Frankfurter (free, ECB-based)
  for major currencies; Open Exchange Rates / exchangerate.host for broader
  coverage). Cache daily rates server-side to limit API calls.
- **Failure handling:** if the rate fetch fails, fall back to **manual rate /
  manual converted-amount entry** so the user is never blocked. Flag the expense
  as "manual rate."
- **Editing FX:** users can override the auto-fetched rate per expense if needed.

---

## 5. Splitting methods (MVP must support all)

For each expense the payer(s) and the split are independent. Supported splits:

1. **Equal** — divide evenly among selected participants. Remainder cents are
   distributed deterministically (e.g. first-N participants get the extra cent)
   so totals reconcile exactly.
2. **Exact amounts** — type each person's amount; must sum to the expense total
   (validated).
3. **Shares / weights** — assign integer shares (a couple = 2, a single = 1);
   split proportionally.
4. **Percentages** — assign percentages; must sum to 100% (validated).
5. **Itemized line items** — break the receipt into items, assign each item to one
   or more people (equal among assignees per item), then handle tax & tip:
   - **Tax & tip are allocated proportionally** to each person's share of the
     itemized subtotal (the "fair" model that matches how a bill really works).
   - Tip can be entered as an amount or a **percentage** (auto-calculated), then
     allocated proportionally.

All methods reduce to a set of per-participant **owed amounts in the home
currency**, which are stored with the expense so settle-up math is simple and
auditable.

---

## 6. Settle-up logic

- **Balance** = Σ(amounts this person paid) − Σ(amounts this person owes), per
  participant, in home currency.
- **Transfer minimization:** run a debt-simplification algorithm (greedy
  largest-creditor / largest-debtor matching) so the group settles in the fewest
  transactions, instead of everyone paying everyone.
- **Rounding:** all money stored as integer **minor units** (cents); zero-decimal
  currencies like JPY handled correctly. Reconciliation guarantees the sum of
  transfers equals the sum of debts exactly.
- Settlement is a *suggestion*; the app does not track whether a transfer was
  actually paid in the MVP (see open questions).

---

## 7. Real-time collaboration

- **Live sync:** when multiple people view a trip, adds/edits/deletes appear
  for everyone in real time (no manual refresh). Fits the "everyone logging
  expenses during the trip" use case.
- **Conflict model:** last-write-wins on a per-expense basis, with every change
  recorded in the activity log so nothing is silently lost.
- **Implementation note:** favor a backend that provides realtime out of the box
  (e.g. Supabase Realtime over Postgres) to avoid hand-rolling websocket infra.

---

## 8. Access, security & privacy

Trust-based by design, but not careless:

- **Unguessable token** in the trip URL (high-entropy, not sequential).
- **Fully open editing** — anyone with the link can add/edit/delete. This is an
  explicit product choice for friend groups, *mitigated by the activity log*.
- **Change history** records actor (claimed name), action, before/after, and
  timestamp — the accountability backstop for an open model.
- **Minimal PII:** we store first names and money amounts, nothing more. No
  emails are required (the "email me the link" step is optional and the address
  is used only to send that one link).
- **Abuse controls:** rate-limit trip creation and FX lookups; size limits on
  trips (participants/expenses) to bound abuse.
- **Data lifetime:** trip persists while the link is used; auto-expire only after
  a long inactivity window (~1 year), with no surprise deletion mid-trip.

---

## 9. Recommended tech stack

The user delegated the stack choice. Recommendation, optimized for a real-product
web app that needs realtime + Postgres + low ops overhead:

| Layer | Choice | Why |
|-------|--------|-----|
| **Framework** | **Next.js (App Router) + TypeScript** | Full-stack in one repo; great DX; easy deploy. |
| **DB + realtime + (future) storage** | **Supabase (managed Postgres + Realtime)** | Gives Postgres *and* live sync without building websocket infra; consolidates auth/storage if ever needed. |
| **ORM / migrations** | **Drizzle** (Prisma acceptable) | Type-safe, lightweight, SQL-first. |
| **Styling / UI** | **Tailwind CSS + shadcn/ui** | Fast to build a clean, responsive, mobile-first UI. |
| **Money** | Integer minor units + a money lib (e.g. **dinero.js**) | Avoids float rounding bugs. |
| **FX rates** | Frankfurter (free) → Open Exchange Rates if broader coverage needed | Cache daily server-side. |
| **Hosting** | **Vercel** (app) + Supabase (data) | Minimal ops; scales fine for this. |

*Open to substitution* — this is a pragmatic default, not a hard requirement.

---

## 10. Data model (first cut)

```
Trip
  id, token (URL key), name, home_currency, created_at, updated_at, last_active_at

Participant
  id, trip_id → Trip, name, color, created_at

Expense
  id, trip_id → Trip, description, category,
  currency, original_amount (minor units),
  home_amount (minor units), fx_rate, fx_rate_locked_at, is_manual_rate,
  split_type (equal|exact|shares|percent|itemized),
  date, created_by_participant_id, created_at, updated_at

ExpensePayer            // supports multiple payers
  expense_id → Expense, participant_id → Participant, amount (minor units)

ExpenseShare            // computed per-participant owed amount (home currency)
  expense_id → Expense, participant_id → Participant, owed_amount (minor units)

LineItem                // itemized splits only
  id, expense_id → Expense, description, amount (minor units)
LineItemAssignment
  line_item_id → LineItem, participant_id → Participant

ActivityLog
  id, trip_id → Trip, actor_participant_id, action, target_type, target_id,
  before (json), after (json), created_at
```

`ExpenseShare` is the denormalized result of whichever split method was used —
storing it keeps settle-up trivial and the math auditable.

---

## 11. Scope

### In scope (MVP)
- Trip creation, link sharing, name-based join.
- All five split methods, including itemized with proportional tax/tip.
- Multiple payers per expense.
- Categories/tags + per-category and per-person trip summaries.
- Multi-currency with rate-locked-at-entry conversion + manual fallback.
- Balances, minimized settle-up, copy/share transfers.
- Live real-time sync.
- Activity/change log.
- Responsive, mobile-first UI.

### Explicitly out of scope (MVP non-goals)
- **No accounts / login** (the core product bet).
- **No in-app payments / money movement** (no processor, KYC, or compliance).
- **No receipt photo upload or OCR** (deliberately not selected).
- **No native mobile apps** (web only for now).
- **No recurring expenses / persistent ongoing groups** (that's the roommate
  product, a different app).
- **No push notifications** (no accounts to notify).

---

## 12. Notable edge cases to handle
- Duplicate participant names (disambiguate by id + color).
- Deleting a participant who already has expenses (block or reassign, with a clear prompt).
- Equal-split remainder cents (deterministic distribution).
- Zero-decimal currencies (JPY) and FX between them.
- FX API outage → manual rate path.
- Concurrent edits to the same expense (last-write-wins + logged).
- Validation: exact amounts sum to total; percentages sum to 100%; itemized items + tax/tip sum to total.

---

## 13. Open questions / future
- **Mark transfers as paid?** MVP suggests transfers but doesn't track payment
  status — worth adding a "settled ✓" toggle soon.
- **Payment deep links** (Venmo/PayPal/PromptPay/bank) — natural next step on top
  of the calculated transfers.
- **Export to CSV/PDF** at settle-up as a durable record / link-loss insurance.
- **Owner safety valve** — a creator-only "lock trip / remove bad entry" power, if
  trust-based openness proves too loose in practice.
- **Receipt photos / OCR** — deferred; would add image storage + parsing.

---

## 14. Decision log (from the interview)
- Audience: **friends on trips** (not roommates/dining/couples).
- Model: **ephemeral**, trip-as-container.
- Platform: **web app**, real product.
- Join: **link + name only, no accounts**.
- Splits: **equal, exact, shares, percentages, itemized** (all five).
- Currency: **multi-currency + auto conversion, rate locked at entry**.
- Settle-up: **calculate + minimize transfers**, pay outside the app.
- Edit rights: **fully open / trust-based** + change history.
- Expense fields: **multiple payers, categories, itemized line items** (no receipt photo).
- Lifecycle: **link is the key, lives long**; optional email-the-link.
- Tax/tip: **proportional to items**.
- Real-time: **live sync**.
- Stack: **delegated** → Next.js + Supabase recommendation.
- This session's deliverable: **the spec** (no code yet).
