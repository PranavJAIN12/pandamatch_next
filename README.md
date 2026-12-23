# PandaMatch — Company Data Discovery

Web application for browsing, searching, and inspecting company data, built with **Next.js**, **TypeScript**, **Tailwind CSS**, **ShadCN UI**, and **Supabase**.

**Live Demo:** [pandamatch-next.vercel.app](https://pandamatch-next.vercel.app)

---

## Key Features

- **Company Data Table** — Structured tabular browsing built with ShadCN / Radix UI primitives (`components/ui/table.tsx`)
- **Search & Filtering** — Real-time client search interface with Lucide icons
- **Supabase Client Integration** — Wired to Supabase (`app/client.ts`) for backend data access
- **TypeScript Architecture** — Typed data models (`CompanyData` in `app/page.tsx`) and configuration

## Tech Stack

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, ShadCN / Radix UI, Lucide Icons
- **Backend:** Supabase (`@supabase/supabase-js`)

## Getting Started

```bash
git clone https://github.com/PranavJAIN12/pandamatch_next.git
cd pandamatch_next
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

> **Configuration Note:** `app/client.ts` currently initializes the Supabase client directly. When deploying your own instance, configure your own Supabase URL and anon key via environment variables.

## Available Scripts

- `npm run dev` — Start development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start production server
- `npm run lint` — Run ESLint
