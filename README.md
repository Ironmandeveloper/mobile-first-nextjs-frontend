# UrbanStay Frontend Reference

A production-style **Next.js frontend reference** built to showcase the kind of work commonly delivered for modern, mobile-first platforms.

This repo is designed as a strong portfolio attachment for roles that ask for:

- user-facing frontend implementation
- mobile-first responsive design
- Figma-to-code execution
- dashboard/admin screens
- clean component structure
- fast iteration and Vercel deployment workflow

## What this project demonstrates

### User-facing frontend
- Mobile-first landing page
- Responsive property/listing grid
- Listing detail screen
- Saved listings screen
- Messages / inbox screen
- Clear spacing, hierarchy, and card-based UI patterns

### Admin dashboard screens
- Dashboard overview
- Properties table
- Leads pipeline screen
- Analytics screen
- Sidebar navigation and reusable layout structure

## Tech stack
- Next.js 14
- React 18
- TypeScript
- App Router
- Plain CSS with reusable utility-style classes

## Project structure

```bash
app/
  (marketing)/
    page.tsx
    saved/page.tsx
    messages/page.tsx
    listings/[id]/page.tsx
  admin/
    page.tsx
    properties/page.tsx
    leads/page.tsx
    analytics/page.tsx
  components/
    AdminSidebar.tsx
    BottomNav.tsx
    ListingCard.tsx
    SiteHeader.tsx
  data/
    mock-data.ts
  globals.css
  layout.tsx
```

## Screens included

### Public / user-facing
- `/` — homepage / discovery
- `/listings/[id]` — listing details
- `/saved` — saved items
- `/messages` — inbox / communication screen

### Admin
- `/admin` — dashboard overview
- `/admin/properties` — property management table
- `/admin/leads` — lead cards / CRM-ready view
- `/admin/analytics` — KPI + chart placeholder layout

## Run locally

```bash
npm install
npm run dev
```

Then open:

```bash
http://localhost:3000
```

## Why this is useful for portfolio sharing

This repository is intentionally structured to present:

- strong frontend architecture
- clean mobile-first implementation
- realistic product UI patterns
- reusable layout and component system
- ability to translate structured product designs into code quickly

It works well as a **GitHub sample** when applying for frontend roles that focus on polished UI implementation, startup velocity, and dashboard-style product work.

## Notes

- This is a frontend reference implementation with mock data.
- It is built to demonstrate coding style, responsiveness, layout quality, and screen composition.
- Live API wiring, auth, and backend integration can be added easily based on project requirements.
