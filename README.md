# Ambassador BookWave Radio (ABR)
> **The Global Voice of Authors** — *"Where Authors' Voices Travel and Books Find Readers."*

A complete full-stack international literary radio broadcasting platform, author directory, book & review catalog, media archive, and role-based Content Management System (`/admin`).

---

## Architecture Overview

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, React Router v7 (`src/`)
- **Backend:** Express.js, TypeScript, Zod validation, Helmet, Rate Limiting, Multer + `sharp` image optimization (`server/`)
- **Database:** Unified SQL client (`server/db/client.ts`) supporting:
  - **SQLite** (`node:sqlite`, zero-config local database at `./data/abr.db`)
  - **PostgreSQL** (`pg`, automatically activated when `DATABASE_URL` is configured in production)
- **Media Storage:** Local optimized storage in `./uploads/custom/` with automatic WebP conversion & resizing for raster uploads, plus audio/video/PDF support and external video embeds.

---

## Quick Start (Local Development)

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment**
   Copy `.env.example` to `.env` and set a strong `SESSION_SECRET`:
   ```bash
   cp .env.example .env
   ```

3. **Run database migrations & demonstration seed**
   ```bash
   npm run migrate
   npm run seed
   ```

4. **Create your initial Super Administrator**
   Option A (CLI):
   ```bash
   npm run setup-admin
   ```
   Option B (Web UI): Start the app and visit `/admin/login` — when zero administrators exist in the database, a secure first-time setup form appears. *(No default public administrator password is ever created.)*

5. **Start development servers (API + Vite Frontend)**
   ```bash
   npm run dev
   ```
   - Public Website: `http://localhost:5173`
   - Backend API: `http://localhost:4000`
   - Administrator Dashboard: `http://localhost:5173/admin`

---

## Production Build & Deployment

```bash
npm run build
npm run start
```

### Environment Variables Requiring Configuration in Production
Configure these in `.env` or your hosting provider's environment variables panel:
- `SESSION_SECRET`: Cryptographically random 64-char secret for session token HMAC hashing.
- `APP_URL` / `CORS_ORIGIN`: Your public domain (e.g., `https://ambassadorbookwaveradio.com`).
- `DATABASE_URL`: PostgreSQL connection string for production managed Postgres (leave empty to use SQLite).
- `PAYSTACK_SECRET_KEY` & `PAYSTACK_PUBLIC_KEY`: For live Nigerian/international Paystack voluntary contributions.
- `FLUTTERWAVE_SECRET_KEY` & `FLUTTERWAVE_PUBLIC_KEY`: For live Flutterwave voluntary contributions.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `ADMIN_NOTIFICATION_EMAIL`: For password reset emails and new author application/contact notifications.

---

## Administrator Roles (Server-Enforced RBAC)

1. **Super Administrator (`super_admin`)**: Complete access including Administrator Accounts and Database JSON Backups.
2. **Content Editor (`content_editor`)**: Manages authors, books, interviews, episodes, author/book reviews, testimonials, and media.
3. **Media Manager (`media_manager`)**: Manages Media Library uploads, video links, Behind the Microphone studio gallery, past projects, and events.
4. **Support Manager (`support_manager`)**: Manages author applications, interview scheduling, contact messages, newsletter subscribers, and voluntary contributions.

---

## Backup & Recovery

- **CLI Backup:** `npm run backup` exports all non-credential tables to `./backups/abr-backup-<timestamp>.json`.
- **Dashboard Backup:** Super Administrators can download a full JSON backup directly from **Admin → 23. Activity Logs → Download Full JSON Backup**.

---

## Removing Demonstration Content

All initial sample authors, books, reviews, projects, and events are marked `is_sample = true` and visibly labelled on the website. When you are ready to replace them with real interviews:
- Go to **Admin → 21. Website Settings** and click **"Remove All Demonstration Sample Content"**.

---

## Key API Endpoints

- `GET /api/health` — Health check
- `GET /api/public/bootstrap` — Public settings, navigation, active social links
- `GET /api/public/home` — Homepage sections, featured author, interviews, books, reviews, studio gallery, portfolio, approved testimonials
- `GET /api/public/authors` & `GET /api/public/authors/:slug`
- `GET /api/public/books` & `GET /api/public/books/:slug`
- `GET /api/public/interviews` & `GET /api/public/interviews/:slug`
- `GET /api/public/episodes`
- `POST /api/public/applications` — Multipart author application submission
- `POST /api/public/newsletter/subscribe` & `/unsubscribe`
- `POST /api/public/contact` — Contact form with honeypot & rate limiting
- `POST /api/public/contributions/initialize` & `/verify` — Paystack & Flutterwave server-side verification
- `POST /api/auth/*` — Setup, login, logout, session check, forgot/reset password
- `/api/admin/*` — Authenticated, RBAC-protected CMS endpoints for all 23 Admin sections
- `GET /sitemap.xml` & `GET /robots.txt` — Dynamic SEO files
