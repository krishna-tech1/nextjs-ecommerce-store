# Next.js Full-Stack E-Commerce Store

Full-stack e-commerce storefront and admin portal built with **Next.js 15**, **React 19**, **TypeScript**, **Tailwind CSS**, **Shadcn UI**, **Sanity CMS**, **Drizzle ORM**, and **Zustand**.

**Live Deployment:** [https://ecommerce-theta-teal.vercel.app](https://ecommerce-theta-teal.vercel.app)

## Tech Stack

- **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Shadcn UI
- **State Management**: Zustand (`store.ts`)
- **Backend & Data**: Next.js API Routes, Server Actions (`actions/`), Drizzle ORM (`drizzle.config.ts`), Sanity CMS
- **Auth & Tooling**: `auth.ts` / `middleware.ts`, ESLint, Vercel

## Project Structure

- `app/(client)/` — Storefront pages, product catalog, and checkout flows
- `app/admin/` — Admin management views
- `app/api/` — Backend API endpoints
- `actions/` & `lib/` — Server actions, Sanity helpers, and DB utilities
- `components/` — Reusable Shadcn UI and storefront components

## Getting Started

```bash
git clone https://github.com/krishna-tech1/nextjs-ecommerce-store.git
cd nextjs-ecommerce-store
npm install
npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
