# NAARZI Storefront (`frontend`)

Customer-facing Next.js 16 (App Router) storefront for NAARZI. See the root [README.md](../README.md) for full monorepo setup instructions.

## Development

```bash
npm install
npm run dev
```

Runs on [http://localhost:3006](http://localhost:3006).

## Scripts

- `npm run dev` — Start development server on port `3006`
- `npm run build` — Build production bundle
- `npm start` — Start production server
- `npm run lint` — Run ESLint

## Environment Variables (`frontend/.env.local`)

- `NEXT_PUBLIC_API_URL` — Backend API base URL (e.g. `http://localhost:5000/api`)
- `NEXT_PUBLIC_SITE_URL` — Public site URL used for canonical metadata, `sitemap.xml`, and `robots.txt`
- `NEXT_PUBLIC_FIREBASE_*` — Firebase web app configuration
