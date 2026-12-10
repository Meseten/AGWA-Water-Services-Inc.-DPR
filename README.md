# AGWA Water Services, Inc.

Management system for a community water district: accounts, meter readings, billing, online and walk-in payments, tickets, and demand forecasting. Four roles share one Firebase-backed app.

**Live:** [agwa-wsinc.vercel.app](https://agwa-wsinc.vercel.app/)

## Who uses it

| Role | What they do |
| --- | --- |
| Customer | See and pay bills, watch water usage, open tickets, read announcements |
| Meter reader | Follow assigned routes on a map and submit readings |
| Clerk / cashier | Search an account, take walk-in payments, print receipts |
| Admin | Batch billing, edit users and routes, run statistics, forecast demand |

## Features

- **Billing.** Generate bills in batches from submitted readings, apply discounts, and keep an audit trail of edits.
- **Payments.** Stripe Checkout for cards, webhook confirmation, and a server-side verification step. Walk-in payments are recorded by the cashier.
- **Demand forecasting.** Random forest and multivariate linear regression over historical consumption, plus a statistics dashboard with Chart.js.
- **Routes.** Assign customers to routes and show them on a Leaflet map, so a meter reader works a street instead of a list.
- **Service interruptions.** Publish an interruption and show affected areas on the map.
- **Support.** Tickets from customers, triaged and answered in the admin view.
- **Offline first.** IndexedDB caching and a PWA manifest keep the app usable on a phone with a weak signal.

## Stack

React 18 + Vite · Tailwind CSS 3 · Firebase (Auth, Firestore) · Firebase Cloud Functions (Node 22) · Stripe · Leaflet · Chart.js · `ml-random-forest`, `ml-regression-multivariate-linear` · PapaParse · React Quill

## Layout

```
src/
├── features/
│   ├── admin/            # batch billing, forecasting, statistics, user and route editing
│   ├── customer/         # bills, checkout, payment and water analytics
│   ├── clerk_cashier/    # account search, walk-in payments
│   ├── meter_reader/     # readings, assigned routes
│   └── common/           # profile, tickets, interruptions, FAQ, policy pages
├── services/             # firebase, stripe, billing, idb, geo, deepseek
├── firebase/             # config and typed Firestore document paths
└── hooks/
api/                      # Cloud Functions: createCheckoutSession, stripeWebhook, verifyPayment
```

## Run it

```bash
npm install
npm run dev
```

The API lives in `api/` and deploys with the Firebase CLI:

```bash
cd api && npm install
firebase deploy --only functions
```

For local Stripe testing, forward webhook events to the functions emulator with the Stripe CLI:

```bash
stripe listen --forward-to localhost:5001/<project-id>/us-central1/stripeWebhook
```

## Secrets

Firebase config and Stripe keys go in `.env.local` and in Cloud Functions config. Never commit them.
