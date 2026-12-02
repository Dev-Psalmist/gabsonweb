# Gabson

Gabson is a digital storefront for bespoke tailoring. It presents the brand's work, clothing collections, fabric options and editorial content, while giving customers a way to request a fitting.

The website includes a lookbook, fabric library, journal and appointment enquiry flow.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Project details

- React and TanStack Start
- Tailwind CSS
- Vite
- Vercel API routes
- Neon PostgreSQL for fitting requests

## Configuration

Set `DATABASE_URL` in the deployment environment. The database schema is in `db/schema.sql`.

Fitting requests are handled by `/api/bookings`. General enquiries can use the concierge route and WhatsApp handoff.