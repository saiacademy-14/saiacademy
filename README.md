# Sai Krupa Academy — Full-Stack Web Application

A refined, database-driven web application for **Sai Krupa Academy** (Banu Nagar, Pudur, Ambattur, Chennai) built with **Next.js 16 (App Router)**, **TypeScript**, **Tailwind CSS**, and **Prisma ORM (SQLite)**.

## Design & Architecture

- **Editorial Aesthetic:** Charcoal Black (`#171717`), elevated `#1F1F1F` surfaces with `1px` hairline borders, Aurora Green (`#39C95A`) primary accents, Crimson Red (`#A31C1B`) secondary accents, **Playfair Display** Bold Italic headings, and **Plus Jakarta Sans** body typography.
- **Strictly Verified Seed Data:** Only verified facts are seeded (`5.0 ★ · 73 Reviews`, Ambattur address, Plus Code `45M5+MM Chennai, Tamil Nadu`, phone `084383 87856`, hours summary `Opens 4 PM Sat · Closes 9 PM`, 5 core programs, and 3 verified reviews). Optional fields (`weeklyHours`, program descriptions/schedules/ages) remain blank until edited by the owner in `/admin`.

## Setup & Running Locally

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Generate Prisma client, push schema, and seed:**
   ```bash
   npm run db:generate
   npm run db:push
   npm run db:seed
   ```
3. **Run in development or production:**
   ```bash
   npm run dev
   # or:
   npm run build && npm run start
   ```
4. **URLs:**
   - Public site: `http://localhost:3000`
   - Admin Dashboard: `http://localhost:3000/admin` (`admin@saikrupaacademy.in` / `SaiKrupa@2026`)
