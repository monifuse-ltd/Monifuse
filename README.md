# Monifuse — UI / UX Prototype 

A design-only copy of the Monifuse product. Same technology and code style as the
main app: **React 19 + TypeScript + TanStack Start (Vite) + Tailwind CSS v4 +
shadcn/ui primitives**. Every screen, layout, component and animation is intact.

## What works and what doesn't

| Area | Status |
| --- | --- |
| Login (`/login`, `/internal/login`) | **Works** — simulated locally in the browser |
| Registration (`/signup`) | **Works** — simulated locally in the browser |
| Sign out | Works (clears the local session) |
| Everything else (balances, transfers, cards, eSIM, bills, savings, admin, CMS, KYC, payments) | — screens render with empty/placeholder state, no data is stored or sent anywhere |


## Run it

```bash
npm install      # or bun install / pnpm install
npm run dev      # http://localhost:8080
```

Sign in with your email address and any password of 6+ characters; registration
accepts any email with an 8+ character password. Social sign-in is
disabled.

## Layout

```
src/
  routes/        file-based routes (landing pages, personal, business, admin, super admin)
  components/
    monifuse/    landing page sections
    app/         dashboard shell, sidebar, cards, UI primitives
    brand/       logo and card artwork
    ui/          shadcn/ui components
  lib/           domain helpers, formatting, mock/demo data
  styles.css     design tokens (Deep Navy + Signal palette, Sora / Manrope)
```

