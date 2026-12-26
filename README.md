# Buffalo Besties · Prototype 1

Private review build for Frank and Sierra. Built December 25, 2026.
Static only: no server, no database, no accounts, no charges, no email.

## Open it

Open `index.html` in any browser. Everything is self-contained in that one file.

## The views (top review bar)

- Landing: the public front door, in Buffalo Besties colors and type
- Apply: application screen and the confirmation email preview
- Log in: email and password shell
- Checkout $5: seat deposit demo, with the Stripe fee shown
- Checkout Match: Perfect Match subscription demo
- Community app (Sierra V3): Sierra's full handoff prototype, unchanged, in a frame
- Support inbox: admin email dashboard demo
- Build notes: what came from where, and what is still mocked

## What came from where

From Sierra's December 25 handoff, copied byte for byte into `sierra/prototype/`:

- `app.js` (78,465 bytes), `index.html` (544), `policies.js` (26,729), `questions.js` (7,868), `styles.css` (23,868)
- `tests/smoke-test.cjs` still passes

From the TalkToTV web app (`/home/ubuntu/trading-companion-ai` at commit b922232), patterns only:

- Landing page architecture (`src/components/LandingPage.tsx`)
- Login form fields and reset link (`src/components/LoginView.tsx`)
- Stripe checkout shell (`src/components/SubscribeView.tsx`)
- Confirmation email card (`backend/postmarkEmailService.ts`)
- Support inbox layout (`src/components/AdminEmailDashboard.tsx`)
- Stack to copy for the real build: React, Vite, Express, Postgres, Supabase Auth, Stripe, Postmark, Railway

New for prototype 1: the public site, the sample prices ($5 seat deposit, $4.99 Perfect Match), the apply screen with email preview, the demo checkout, the support inbox data, and the build notes page.

## Prices and math used on the page

- Stripe: 2.9% + 30 cents per charge, plus 0.7% for Billing on subscriptions
- $0.99 a month: about 34% eaten by fees, so it was dropped
- $4.99 a month: about 48 cents in fees
- $5 seat deposit: $4.55 reaches the club

## Rebuild

Source template: `~/.hermes/cache/scratch/sierra/shell-template.html`
Builder: `~/.hermes/cache/scratch/sierra/build_prototype.py`

Run `python3 ~/.hermes/cache/scratch/sierra/build_prototype.py` to inline Sierra's
prototype and rewrite `index.html`.
