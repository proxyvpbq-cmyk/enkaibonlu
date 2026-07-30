# Art Gallery Website

A premium digital fine art gallery website inspired by artagency.site, built with React + Vite (frontend) and Express + PostgreSQL (backend). Dark midnight-blue aesthetic, cinematic typography, and a hidden admin panel for content management.

## Features

- **Public gallery** — Hero, featured artworks, full collection grid, artwork detail pages
- **About page** — Two-column layout: owner biography + artwork introduction (both editable via admin)
- **Disclaimer footer** — Shown on every page, editable via admin
- **Hidden admin panel** — Accessible only at `/admin-studio` (not linked in navigation)
  - Add/edit/delete artworks (image via URL, title, date, content)
  - Toggle featured status for homepage hero
  - Edit owner bio, artwork intro text, site name, tagline, disclaimer, contact info
  - Password-protected login

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, TypeScript, Tailwind CSS v4, Framer Motion |
| Routing | Wouter |
| API Client | TanStack React Query + Orval-generated hooks |
| Backend | Node.js 24, Express 5, TypeScript |
| Database | PostgreSQL + Drizzle ORM |
| Validation | Zod v3 |
| Session | express-session (cookie-based) |
| Monorepo | pnpm workspaces |

## Quick Start (Local)

### Prerequisites
- Node.js 20+
- pnpm 9+
- PostgreSQL database

### 1. Clone & install

```bash
git clone <your-repo-url>
cd art-gallery
pnpm install
```

### 2. Set environment variables

Create a `.env` file (or set these in your shell):

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/artgallery

# Session secret (change this!)
SESSION_SECRET=your-secret-key-here

# Admin password (default: admin123 — CHANGE THIS!)
ADMIN_PASSWORD=your-admin-password
```

### 3. Push the database schema

```bash
pnpm --filter @workspace/db run push
```

### 4. Start development servers

In two separate terminals:

**API server (port 8080):**
```bash
pnpm --filter @workspace/api-server run dev
```

**Frontend (port 3000):**
```bash
pnpm --filter @workspace/art-gallery run dev
```

Then open [http://localhost:3000](http://localhost:3000).

The hidden admin panel is at: [http://localhost:3000/admin-studio](http://localhost:3000/admin-studio)  
Default admin password: `admin123`

## Running on GitHub Codespaces

1. Open the repo in a GitHub Codespace
2. Create a PostgreSQL database (or use a cloud service like Neon, Supabase, or Railway)
3. Set the environment variables in the Codespace secrets
4. Follow the Quick Start steps above

## Deployment

### Frontend (Static)

```bash
pnpm --filter @workspace/art-gallery run build
# Output: artifacts/art-gallery/dist/public/
```

Deploy the `dist/public/` folder to Vercel, Netlify, or Cloudflare Pages.

> **Note:** For static deployment, the frontend needs the API server to be deployed separately (e.g., Railway, Render, Fly.io).

### API Server

```bash
pnpm --filter @workspace/api-server run build
# Output: artifacts/api-server/dist/index.mjs
node artifacts/api-server/dist/index.mjs
```

Set the `PORT`, `DATABASE_URL`, `SESSION_SECRET`, and `ADMIN_PASSWORD` environment variables on your server.

## Project Structure

```
├── artifacts/
│   ├── art-gallery/          # React + Vite frontend
│   │   └── src/
│   │       ├── pages/
│   │       │   ├── Home.tsx          # Landing page with hero + featured artworks
│   │       │   ├── Collection.tsx    # Full artwork grid
│   │       │   ├── ArtworkDetail.tsx # Single artwork page
│   │       │   ├── About.tsx         # Owner bio + artwork intro (two-column)
│   │       │   ├── Contact.tsx       # Contact page
│   │       │   └── AdminStudio.tsx   # Hidden admin panel (/admin-studio)
│   │       ├── App.tsx       # Router setup
│   │       └── index.css     # Theme (midnight navy palette)
│   └── api-server/           # Express backend
│       └── src/routes/
│           ├── artworks.ts   # CRUD for artworks
│           ├── settings.ts   # Site settings
│           └── admin.ts      # Auth (login/logout/status)
├── lib/
│   ├── api-spec/
│   │   └── openapi.yaml      # OpenAPI contract (source of truth)
│   ├── api-client-react/     # Generated React Query hooks
│   ├── api-zod/              # Generated Zod schemas
│   └── db/src/schema/        # Drizzle schema (artworks + site_settings)
└── pnpm-workspace.yaml
```

## Admin Panel

The admin panel is intentionally hidden from the public navigation. Access it at:

```
/admin-studio
```

**Default password:** `admin123`  
**Change it** by setting the `ADMIN_PASSWORD` environment variable.

From the admin panel you can:
- Add new artworks with an image URL, title, date, and description
- Edit or delete existing artworks
- Toggle which artworks appear on the homepage (featured)
- Edit site settings: owner name, bio, artwork intro text, site name/tagline, disclaimer, contact info

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/artworks` | List all artworks |
| POST | `/api/artworks` | Create artwork (admin) |
| GET | `/api/artworks/featured` | List featured artworks |
| GET | `/api/artworks/:id` | Get artwork detail |
| PUT | `/api/artworks/:id` | Update artwork (admin) |
| DELETE | `/api/artworks/:id` | Delete artwork (admin) |
| GET | `/api/settings` | Get site settings |
| PUT | `/api/settings` | Update settings (admin) |
| POST | `/api/admin/login` | Admin login |
| POST | `/api/admin/logout` | Admin logout |
| GET | `/api/admin/status` | Check auth status |

## License

All artwork displayed is subject to the disclaimer text configured in the admin panel.
