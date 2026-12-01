# Akshara Pindi Vantalu

A bilingual storefront for a Hyderabad homemade Pindi Vantalu shop. The app is built on the existing Lovable React, TypeScript, TanStack Start and Tailwind scaffold.

> **Implementation status:** The current repository contains a working storefront backed by a development-only in-code catalogue. Supabase persistence, server-side order/enquiry endpoints, protected admin, and Razorpay are **not implemented or configured**. Ordering is disabled by default. Do not use the sample prices or catalogue for real orders.

## What is in this version

- Home, Shop, product detail, Hampers, Bulk Orders, Cart and Checkout pages.
- English/Telugu navigation and product content, with language preference and cart retained in the browser.
- Product search across English and Telugu names, categories, selectable pack variants and INR price display.
- Four clearly marked development sample products, including a festival hamper; sample products cannot be ordered.
- Unset business details and disabled ordering rather than invented phone, pickup, delivery or payment information.
- Accessible CSS motion and reduced-motion support, with no motion library.

See [`roadmap.md`](roadmap.md) for the remaining backend, admin, real-business-data and payment work.

## Run locally

Requirements: Bun and Git. From the repository directory:

```sh
bun install
bun run dev
```

Open the local URL printed by Vite. Useful checks:

```sh
bun run test
bun run lint
bun run build
```

The repository also has `format` and `preview` scripts in `package.json`.

## GitHub and Lovable sync

This repository is connected to a Lovable project. In Lovable, open the project settings and connect or sync its GitHub repository. Once connected, commits on the configured branch sync between GitHub and Lovable. Keep that branch in a working state; do not force-push or rewrite its published history. For local work, clone the repository, make a branch when appropriate, and push changes through the normal Git workflow.

```sh
git clone https://github.com/Srikanthkesani2/Akshara-Pastries-shop.git
cd Akshara-Pastries-shop
bun install
```

## Supabase and ordering readiness

There is currently no Supabase client configuration, `supabase/` migrations or seed, Auth role setup, RLS policy, or validated server endpoint in this repository. No Supabase environment variables are currently consumed. Connecting a project in the Supabase dashboard alone will **not** make checkout or enquiries persist. The app must remain in its unconfigured state until the backend work is implemented and verified.

When implementing the backend, use Supabase Postgres for products and variants, inventory/fresh capacity, business settings, orders and item price snapshots (integer paise), enquiries and approved reviews. Add migrations and a development-only seed under `supabase/`; enable RLS and keep customer order/enquiry records private. Public submissions must go through validated, rate-limited server endpoints. The server must recheck current prices, availability, capacity and delivery/pickup rules. Confirmations must update stock/capacity atomically. Do not expose service-role credentials in browser code.

### First admin account

A protected admin dashboard and server-enforced admin role do not exist yet, so there is no safe admin setup flow in the current version. After adding Auth, migrations, RLS and server authorization:

1. Apply the reviewed schema and RLS migrations to the intended Supabase project.
2. Create the first user through Supabase Auth (or its approved invitation flow).
3. Grant the admin role through a trusted, server-side bootstrap process or restricted SQL migration using the actual role schema; never grant it from client code or public user metadata.
4. Verify that a non-admin cannot access admin data or mutations and that the admin can update catalogue/settings and manage orders.

Document the exact bootstrap procedure with the migration that introduces the role table/policy. Do not run guessed SQL against a production database.

### Environment variables

The current app has **no required `.env` values** and does not read the variables below. These are suggested names for the planned integration; keep the implementation, deployment secrets and documentation in sync when it is added:

| Variable | Intended use | Exposure |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL for browser client | Public configuration |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon/publishable key; access must be constrained by RLS | Public configuration |
| `SUPABASE_URL` | Project URL for server endpoints, if needed separately | Server environment |
| `SUPABASE_SERVICE_ROLE_KEY` | Privileged server-only operations | **Server secret; never prefix with `VITE_`** |
| `RAZORPAY_ENABLED` | Payment feature flag; default `false` | Server environment |
| `RAZORPAY_KEY_ID` | Razorpay server-created order / checkout configuration | Server environment unless explicitly returned by the server for checkout |
| `RAZORPAY_KEY_SECRET` | Razorpay API authentication | **Server secret** |
| `RAZORPAY_WEBHOOK_SECRET` | Webhook signature verification | **Server secret** |

Do not commit `.env` files or secret values. Add only non-secret placeholders to a future `.env.example` after the corresponding integration exists.

## Replacing development seed data

The sample catalogue is currently defined in [`src/lib/catalog.ts`](src/lib/catalog.ts), and its records are marked `isSample: true`. Before enabling real ordering:

- Replace the local catalogue with published, owner-approved products, bilingual descriptions, actual variants, prices, stock/capacity and photography.
- Ensure sample records are not inserted into production. If a development database seed is added, keep it separate from production migrations and guard it from production execution.
- Keep ordering disabled until backend validation, fulfillment rules, policies and real contact details are configured and tested.
- Remove or replace the sample records and sample-only code paths once the production catalogue is served from Supabase; do not convert the illustrative prices into real prices by assumption.

## Razorpay implementation checklist

Payment is not currently integrated or simulated. Keep payment disabled until all of the following are complete:

- [ ] Configure server-only Razorpay credentials and keep the feature flag off by default.
- [ ] Implement an authenticated server-side order-creation endpoint that derives the payable amount from the server-validated cart and stores the provider order reference.
- [ ] Verify payment signatures and webhook signatures on the server; verify captured status, amount and currency against the stored order before marking it paid.
- [ ] Make webhook processing idempotent, including duplicate and out-of-order delivery handling.
- [ ] Test success, failure, cancellation, amount mismatch, invalid signature, duplicate webhook and retry scenarios in Razorpay test mode.
- [ ] Enable live credentials only after the test checklist and production webhook URL are verified.

Never show a simulated successful payment or mark an order paid based on a browser redirect. No live Razorpay integration has been tested.

## Business configuration before launch

Real product prices and availability, business contact details, pickup address and hours, delivery PIN codes and fees, policies, and WhatsApp number must come from the business owner and be configured in the backend. Do not invent these details. Until they are configured, show the feature as unavailable rather than promising delivery, pickup or accepted orders.
