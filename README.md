# NAARZI E-Commerce

Full-stack e-commerce platform for **NAARZI**, consisting of a customer storefront (`frontend`), an admin dashboard (`admin`), and a REST API (`backend`).

## Architecture

| App | Stack | Dev Port | Location |
| --- | --- | --- | --- |
| Storefront | Next.js 16, React 19, Tailwind CSS v4, Framer Motion, GSAP, Lottie, Firebase | `3006` | `frontend/` |
| Admin Panel | Next.js 16, React 19, Tailwind CSS v4, Framer Motion | `3007` | `admin/` |
| Backend API | Express 5, MongoDB (Mongoose 9), JWT, Firebase Admin, Razorpay, Cloudinary, Zod | `5000` | `backend/` |

## Repository Structure

```text
Naarzi_Ecom/
├── frontend/               # Customer storefront (Next.js App Router)
│   └── src/
│       ├── app/            # Pages: /, /shop, /products/[slug], /checkout, /account, /wishlist, policies, sitemap, robots
│       ├── components/     # UI sections, drawers, modals, product cards/detail
│       ├── context/        # AppContext (cart, wishlist, auth state)
│       └── lib/            # API client, Firebase, Razorpay, Cloudinary, SEO helpers
├── admin/                  # Admin dashboard (Next.js App Router)
│   └── src/
│       ├── app/            # /login and dashboard pages (products, orders, categories, inventory, customers, coupons, banners, marketing, reviews, settings)
│       ├── components/     # AdminProvider, AdminShell, ProductForm, shared UI
│       └── lib/            # Admin API client, currency/CSV/image/status helpers
├── backend/                # Express 5 API server
│   ├── index.js            # App entry point, security middleware (Helmet, CORS, CSRF origin check, mongo-sanitize, rate limiting)
│   ├── scripts/            # One-off utility scripts (createAdmin.js, migrateBrandCategories.js)
│   └── src/
│       ├── config/         # DB, Cloudinary, Firebase Admin, Razorpay, allowed origins
│       ├── controllers/    # Route handlers
│       ├── jobs/           # Cron job (releaseAbandonedStock.js)
│       ├── middleware/     # Auth, error handling, rate limiting, Zod validation
│       ├── models/         # Mongoose schemas
│       ├── routes/         # API route definitions
│       └── utils/          # Email, refunds, order status transitions, validation schemas
└── .env.example            # Storefront environment template
```

## Getting Started

### Prerequisites

- Node.js (with `--experimental-require-module` support for the backend)
- MongoDB database
- Optional external service credentials (Cloudinary and Razorpay support mock values for local development)

### 1. Install Dependencies

Install dependencies in each workspace:

```bash
cd backend && npm install
cd ../frontend && npm install
cd ../admin && npm install
```

### 2. Configure Environment Variables

Never commit real `.env`, `.env.local`, or Firebase service account JSON files.

#### Backend (`backend/.env`)

Reference `backend/.env.example`:

- `PORT` (default `5000`)
- `NODE_ENV` (`development` or `production`)
- `MONGODB_URI`
- `JWT_SECRET`, `JWT_EXPIRE`
- `CLIENT_URL` (comma-separated storefront origins for CORS, e.g. `http://localhost:3006`)
- `ADMIN_CLIENT_URL` (comma-separated admin origins for CORS, e.g. `http://localhost:3007`)
- `CLOUDINARY_CLOUD_NAME` (`mock_cloud_name` for local mock mode), `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- `RAZORPAY_KEY_ID` (`rzp_test_mockkeyid123` for local mock mode), `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`
- `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`
- Optional email settings: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, or `BREVO_API_KEY` / `RESEND_API_KEY`, and `MAIL_FROM_EMAIL`

#### Storefront (`frontend/.env.local`)

Reference `.env.example` at the repo root:

- `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:5000/api`)
- `NEXT_PUBLIC_SITE_URL` (production storefront URL for canonical links, sitemap, and structured data)
- `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`, `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`, `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`, `NEXT_PUBLIC_FIREBASE_APP_ID`, `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID`

#### Admin (`admin/.env.local`)

Reference `admin/.env.example`:

- `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:5000/api`)
- `NEXT_PUBLIC_STORE_URL` (storefront URL for the back-to-store link on `/login`)

### 3. Run Locally

Run each service in a separate terminal:

```bash
# Backend API (http://localhost:5000)
cd backend
npm run dev

# Storefront (http://localhost:3006)
cd frontend
npm run dev

# Admin Dashboard (http://localhost:3007)
cd admin
npm run dev
```

### Creating an Admin Account

Edit `backend/scripts/createAdmin.js` with your admin email and a strong password, then run it once from `backend/`:

```bash
node scripts/createAdmin.js
```

Change the password after your first login.

## Backend API Endpoints

All API routes are mounted under `/api`:

- `/api/auth` — Authentication and OTP flows
- `/api/categories` — Product categories
- `/api/products` — Catalog, product details, and reviews
- `/api/cart` — Shopping cart
- `/api/wishlist` — Customer wishlist
- `/api/orders` — Order placement and tracking
- `/api/payment` — Razorpay payment and webhook verification
- `/api/coupons` — Discount coupons
- `/api/promo-banners` — Promotional banners
- `/api/settings` — Store settings
- `/api/notifications` — Notifications
- `/api/upload` — Media uploads
- `/api/admin` — Admin management endpoints

## Production Scripts

- **Backend**: `npm start` (`node --experimental-require-module index.js`)
- **Frontend / Admin**: `npm run build` followed by `npm start`
