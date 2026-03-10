# DICE Tech Architecture

## Recommended Stack
Frontend:
- Next.js
- TypeScript
- Tailwind CSS
- Framer Motion

Commerce:
- WooCommerce backend
- Stripe for payments
- Tapstitch connected through WooCommerce if supported by your store setup

Testing:
- Playwright

Version Control:
- GitHub

Deployment:
- Vercel for frontend
- WooCommerce hosted separately

## Core Pages
- Home
- Shop
- The Six
- Today's Roll
- Archive
- Product Detail
- About
- FAQ

## Core Systems
### 1. Seasonal Catalog System
Stores the current active season and its 6 rare products.

### 2. Daily Roll System
Chooses 1 of the 6 products each day and stores the result.

### 3. Product Availability System
Only the rolled product is purchasable.
Other products remain visible but unavailable.

### 4. Checkout System
Customer proceeds to payment through Stripe-backed commerce flow.

### 5. Fulfillment System
Orders route through WooCommerce into Tapstitch for print-on-demand fulfillment.

## Suggested Repo Structure
- app/
- components/
- lib/
- public/
- docs/
- .github/workflows/

## Suggested Branches
- main
- dev

Feature branches:
- feature/homepage
- feature/the-six
- feature/daily-roll
- feature/stripe
- feature/woocommerce
- feature/tapstitch

## Git Rules
- Never push directly to main.
- Use pull requests.
- Merge feature branches into dev first.
- Merge dev into main when stable.
