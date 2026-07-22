# Inventory Management Dashboard

A full-stack inventory management application with a modern dashboard, product and expense tracking, and rich analytics. Built with Next.js 15 and React 19 on the frontend, and a Node/Express + Prisma + PostgreSQL API on the backend.

## Features

- **Dashboard** with sales, purchase, and expense summaries plus popular-product widgets and charts
- **Inventory** view backed by MUI's DataGrid
- **Products** — searchable list with a create-product modal and star ratings
- **Expenses** — breakdown by category with an interactive pie chart
- **Users** — searchable user directory
- **Settings** — user preferences panel
- **Dark mode**, collapsible sidebar, and persisted UI state via Redux Persist

## Tech Stack

**Frontend (`/client`)**
- Next.js 15 (App Router) · React 19 · TypeScript
- Redux Toolkit + RTK Query · React Redux · Redux Persist
- Tailwind CSS · MUI (Material UI 6) · MUI X Data Grid
- Recharts · Lucide Icons

**Backend (`/server`)**
- Node.js · Express · TypeScript
- Prisma ORM · PostgreSQL
- Helmet · CORS · Morgan


## Getting Started

### 1. Backend

```bash
npm install
```

Create a `.env` file in `/server`:

```env
DATABASE_URL="postgresql://user:password@host:5432/inventory"
PORT=8000
```

Run migrations and seed the database:

```bash
npx prisma migrate dev
npm run seed
```

Start the API:

```bash
npm run dev
```

The API runs on `http://localhost:8000`.

### 2. Frontend

```bash
cd client
npm install
```

Create a `.env.local` file in `/client`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

Start the dev server:

```bash
npm run dev
```

## Scripts

**Client**
| Command | Description |
|---|---|
| `npm run dev` | Start Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve production build |
| `npm run lint` | Run ESLint |

**Server**
| Command | Description |
|---|---|
| `npm run dev` | Start API with hot reload |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm run start` | Build and run compiled server |
| `npm run seed` | Seed the database from `prisma/seedData` |
