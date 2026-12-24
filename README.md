# RYDER

**Every bike and scooter rental shop near you, in one app.** Customers compare vehicles and prices across independent rental shops and book any of them online. They pay only the vehicle's reservation fee, or the full rent if they prefer, and the rest at the shop. Shop owners get a dashboard for vehicles, prices, availability, staff and bookings. RYDER earns from a monthly shop subscription, not from commission.

Built for real rental shops in Vadodara, India, and designed from day one for production scale.

> **This is a showcase.** RYDER is a commercial product, so its source code is private. This page explains what it does and how it is built. Reviewers from hiring teams can get read access to the code on request: open an issue in this repository or contact me through my GitHub profile.
>
> **Live demo: [ryder-umber.vercel.app](https://ryder-umber.vercel.app)**. Browse a demo shop, search by time and see full price breakdowns. It holds demo data and test payments only, and login opens once WhatsApp verification is complete. A feature walkthrough video is coming soon.

![RYDER home page](docs/screenshots/home.jpg)

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/home-phone.jpg" alt="Home on a phone"></td>
    <td width="33%"><img src="docs/screenshots/shop-phone.jpg" alt="A shop's page on a phone: every model with how many are free"></td>
    <td width="33%"><img src="docs/screenshots/vehicle-phone-dark.jpg" alt="A vehicle's page on a phone, dark mode"></td>
  </tr>
  <tr>
    <td align="center">Search on a phone</td>
    <td align="center">A shop's own page</td>
    <td align="center">Vehicle page, dark mode</td>
  </tr>
</table>

| Search results, grouped by shop | Shop dashboard |
|---|---|
| ![Search results](docs/screenshots/search.jpg) | ![Shop dashboard](docs/screenshots/dashboard.jpg) |

---

## At a glance

| | |
|---|---|
| **What** | A two-sided marketplace and rental-management platform: customer website, shop dashboard, admin console |
| **Scale it is tested at** | 300 shops, 6,000 vehicles, 50,000 customers, about 1 million bookings |
| **Tests** | 360+ unit and integration tests against a real PostgreSQL database, role checks over HTTP, and browser tests in real Chrome |
| **Stack** | Next.js 16, React 19, TypeScript (strict), PostgreSQL, Drizzle ORM, Tailwind CSS 4, Razorpay, Vitest, Playwright |
| **Status** | Feature-complete for launch; going live with pilot shops |

## What it does

| For | Features |
|---|---|
| **Customers** | Home page with a swipe row per shop · nearest shops first (the location never leaves the phone) · search every shop for today or tomorrow, with results grouped by shop · each shop's page shows every model with "N of M free" · pick any free vehicle or a specific registration number · full price breakdown before paying · pay only the reservation fee, or the full rent, online · 5-minute hold while paying · free cancellation window with a live countdown · booking history with directions |
| **Shop owners** | Register a shop · opening hours · vehicles with hourly and 24-hour prices, reservation fee, minimum hours and deposit · add many of the same model at once · 2–6 photos per vehicle · late-return charge · staff accounts · availability calendar · one-tap "Open for bookings" switch · monthly plans recharged like a phone plan, plus extra vehicles mid-month · booking PDF for any date range · stats |
| **Shop staff** | Accept or decline requests within 10 minutes · mark pickup (after checking documents) and return · block time for walk-in and phone customers in two taps · give a waiting customer another vehicle, with both sides agreeing |
| **Admin** | Approve shops (starts a 30-day free trial) · console for shops, vehicles, customers and bookings · edit plans with rules that never hurt a shop already on one · suspend a shop or vehicle: upcoming bookings are cancelled and refunded at once |
| **Everyone** | Phone + one-time-code login (WhatsApp), no passwords · light and dark mode · Terms, Privacy, Refunds and Contact pages generated from the same rules the app runs on |

## Engineering highlights

### Double bookings are impossible, not just unlikely

Bookings and shop blocks share one occupancy table guarded by a PostgreSQL exclusion constraint:

```sql
ALTER TABLE vehicle_occupancy ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (vehicle_id WITH =, occupied_range WITH &&)
  WHERE (is_active);
```

The database itself refuses a second booking for an overlapping time, whatever the application does. A test fires 20 parallel attempts at the same slot and requires exactly one to succeed. A 5-minute checkout hold is a row that only counts while `now < hold_expires_at`, so no background job is needed to free it.

### Payments that are correct in any order

```mermaid
sequenceDiagram
    participant C as Customer
    participant R as RYDER
    participant P as Razorpay
    participant S as Shop
    C->>R: Reserve (5-minute hold)
    R->>P: Create order (manual capture)
    C->>P: Pay
    P-->>R: Checkout callback and signed webhook (either first, maybe twice)
    R->>R: One idempotent function secures the slot
    alt Shop confirms by hand
        R->>S: Request: accept within 10 minutes
        S->>R: Accept
    end
    R->>P: Capture the money
    R->>R: Shop's share held until pickup time
```

- Every payment is only **authorized** first and **captured** when the shop accepts. Money that is never captured is returned by Razorpay automatically.
- The checkout callback and the signed webhook run the **same idempotent function**, so a payment that arrives twice, late, or after the slot was taken is handled correctly.
- Before money is taken, the payment is **marked**. If the server stops or a reply is lost, a background sweeper asks Razorpay what really happened and refunds anything taken for a booking that didn't go ahead.
- **Part refunds** (a late cancel of a fully paid booking, a no-show, a cheaper vehicle given instead) are tracked as a target and an amount refunded, with one idempotency key per target, so a retry can never refund twice.

### One state machine, one audit log

```mermaid
stateDiagram-v2
    [*] --> HOLD
    HOLD --> EXPIRED: 5 min, no payment
    HOLD --> PENDING_ACCEPTANCE: paid, shop confirms by hand
    HOLD --> CONFIRMED: paid, auto-confirm shop
    PENDING_ACCEPTANCE --> CONFIRMED: accepted
    PENDING_ACCEPTANCE --> DECLINED: declined (refunded)
    PENDING_ACCEPTANCE --> EXPIRED: no answer in 10 min (refunded)
    CONFIRMED --> ACTIVE: picked up, documents checked
    ACTIVE --> COMPLETED: returned
    CONFIRMED --> NO_SHOW: not picked up in time
    CONFIRMED --> CANCELLED_BY_CUSTOMER
    CONFIRMED --> CANCELLED_BY_SHOP
    CONFIRMED --> CANCELLED_BY_PLATFORM: shop locked or suspended
```

Every status change goes through a single function that checks the move is allowed, applies it only if the booking is still in the expected state (so two people can't both act), and writes an event row: who, when, from, to and why.

### Business rules enforced twice

Rules live in a framework-free domain layer (pricing, availability, booking states, subscriptions, permissions), so a future mobile app can reuse them. The important ones are also database constraints. Example: rent can never be lower than the reservation fee. The app checks it with the real pricing formula, and a `CHECK` constraint refuses any write that breaks it.

### Security

- Login built from scratch: 6-digit codes stored only as HMAC hashes, 5-minute expiry, 5 attempts counted atomically (20 parallel guesses can't beat the limit), rate limits per phone and per IP. Sessions are random tokens; only their hash is stored.
- One access-check helper behind every server action, route and private page: login, role, shop membership and shop state.
- A strict Content Security Policy, signed and idempotent webhooks, uploads identified by their content rather than their name.
- Error reports mask phone numbers, codes, payment ids and tokens before they leave the server.

### Built and measured at production size

A load script fills a separate database with 300 shops, 6,000 vehicles, 50,000 customers and about 1 million bookings over two years, and a check script times every busy page and job against targets (search under 0.3 s, any page's data under 1 s, a background tick under 1 s). It found and fixed:

| Problem | Before | After |
|---|---|---|
| Background sweeper read every booking each minute | 8.6 s | 0.2 s (partial indexes that hold only open bookings) |
| Booking search read the whole table | 4 s | 0.08 s |
| No-show check walked the whole history | 20 s | 2 ms (ordered to match the open-bookings index) |
| A busy shop's 3-month booking PDF never finished | minutes | about 2 s for 116 pages (pages planned in code, drawn with pdfkit) |

### Time and money done carefully

- Money is integer paise everywhere; no floating-point rupees.
- Times are stored in UTC and shown in India time through one helper module.
- Tests inject a fake clock, to prove a hold still blocks at 4:59 and frees the slot at 5:01, that a free trial turns into a grace period at exactly midnight India time, and more.

### Fair to everyone

- A late customer pays for every **started** 15 minutes; the next customer, who had to wait, gets back every **full** 15 minutes, capped at what the shop collected, so the shop never loses money.
- A recharge always starts where the paid time ends, so nobody loses a paid day. Extra vehicles mid-month cost only the days left.
- Six months after a shop stops paying, its records are deleted to protect customers' privacy, after a PDF of its whole history is saved and the owner is warned twice. Money records stay for tax.

## Architecture

```mermaid
flowchart LR
    subgraph Phone["Customer's phone"]
        UI[Customer website]
    end
    subgraph Shop["Shop"]
        DASH[Shop dashboard]
    end
    subgraph App["Next.js app on Vercel, Mumbai"]
        PAGES[Pages and server actions]
        DOMAIN[Domain rules: pricing, availability, states, subscriptions]
        SWEEP[Sweeper: expiries, reminders, refunds, SMS outbox]
    end
    DB[(PostgreSQL, Mumbai)]
    RZP[Razorpay]
    WA[WhatsApp Cloud API]
    CLD[Cloudinary photos]
    UI --> PAGES
    DASH --> PAGES
    PAGES --> DOMAIN
    SWEEP --> DOMAIN
    DOMAIN --> DB
    PAGES <--> RZP
    SWEEP --> RZP
    PAGES --> WA
    PAGES --> CLD
```

```
src/
  app/                 pages and server actions (customer, /business, /admin)
  server/domain/       business rules, no framework code
  server/availability/ holds, blocks, search, the occupancy table
  server/bookings/     checkout, payments, accept/decline, pickup/return, cancelling, the sweeper
  server/subscriptions/ trial, grace and lock, recharges, extra vehicles, data retention
  server/auth/         login codes, sessions, the access-check helper
  server/integrations/ Razorpay, WhatsApp/SMS and photo storage behind small interfaces
tests/                 unit, integration (real PostgreSQL) and browser tests
```

## How it was built

RYDER was built phase by phase against a written specification, with each phase closed by a gate that had to pass before the next began: foundation, shops and vehicles, the availability engine, bookings and payments, the customer website, subscriptions, reports and admin, then hardening. Every product decision is recorded with its date and reason in a decisions log, and every change is checked with type checks, lint, the full test suite, role checks and a live check before it is committed.

## Tech stack

**Next.js 16** (App Router, Server Actions, Cache Components) · **React 19** · **TypeScript** (strict) · **Tailwind CSS 4** (design tokens, light and dark) · **PostgreSQL** (exclusion constraints, partial indexes, CHECK constraints) · **Drizzle ORM** with SQL migrations · **Zod** · **Vitest** · **Playwright** · **Razorpay** · **pdfkit** · **Cloudinary** · **WhatsApp Cloud API** · **Sentry** · **Vercel** · **GitHub Actions**

---

Built by **Milind Chandora**. © All rights reserved; the screenshots show demo data.
