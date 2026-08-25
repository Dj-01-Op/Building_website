# JR Printing & Packaging — Starter Project

## 1. Install dependencies
```
npm install
```

## 2. Run it locally (works immediately, no Supabase needed yet)
```
npm run dev
```
Open http://localhost:3000 — the site runs on the seed data in `data/products.js`
until you connect Supabase.

## 3. Connect Supabase (real database)
1. Create a free project at https://supabase.com
2. In the SQL editor, run:
```sql
create table products (
  id text primary key,
  name text not null,
  price numeric,
  description text,
  image_url text,
  min_order_qty int
);

create table enquiries (
  id uuid default gen_random_uuid() primary key,
  name text,
  phone text,
  message text,
  created_at timestamp default now()
);
```
3. Copy `.env.local.example` to `.env.local` and fill in your project URL and anon key
   (found in Supabase: Project Settings → API).
4. Restart `npm run dev` — the site now reads/writes real data.

## 4. Folder guide
- `app/` — every page and the API route (Next.js "App Router")
- `components/` — Navbar, Footer, WhatsApp button
- `data/products.js` — fallback product data (used until Supabase is connected)
- `lib/supabaseClient.js` — connects to Supabase if env vars are set
- `public/` — put real images here later (logo, product photos, gallery)

## 5. Deploy later
Push this repo to GitHub, then import it at https://vercel.com — one click,
free, gives you a live https:// link.
