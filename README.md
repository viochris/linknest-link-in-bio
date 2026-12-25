<div align="center">

# 🔗 LinkNest — Full-Stack Link-in-Bio Platform

**A customizable, Supabase-backed link-in-bio platform featuring a public profile page, an authenticated admin dashboard with drag-and-drop link management, AI-generated link copywriting, a Google Search powered Discover tab, dynamic Open Graph previews, and real time-series click analytics.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-linknest--link--in--bio.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://linknest-link-in-bio.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-viochris%2Flinknest--link--in--bio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/viochris/linknest-link-in-bio)
[![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Gemini API](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vibe Coded](https://img.shields.io/badge/Vibe%20Coded-Google%20AI%20Studio%20%2B%20Gemini-4285F4?style=for-the-badge)](https://ai.studio)

<br />

<img src="img/01-landing-desktop.png" alt="LinkNest landing page showing hero copy, live mobile profile preview mockup, and navigation controls" width="860" />

<br />

<sub>Landing page viewport (<code>2400×1500</code> Retina HD): value proposition, live mobile profile mockup, quick links to Silvio's public page, and authentication entry points.</sub>

<br /><br />

**[Live Demo](https://linknest-link-in-bio.vercel.app/)** · **[Overview](#overview)** · **[Problem and Solution](#problem-and-solution)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Architecture & State Flow](#architecture-and-state-flow)** · **[Database Schema & RLS](#database-schema-and-rls)** · **[API Reference](#api-reference)** · **[Getting Started](#getting-started)** · **[Roadmap](#roadmap)**

</div>

---

## Important Notice

* **AI-Generated Copy and Search Grounding:** Link descriptions generated through `/api/generate-description` and trending items surfaced on the **Discover** tab use Google Gemini models (including Google Search grounding). Generated copy and search snippets should always be reviewed before publishing, since automated summaries can occasionally misstate details or reflect outdated page metadata.
* **Demo Mode and Local Simulator Behavior:** The **Try Demo Account (Guest Mode)** button provides immediate access to a pre-seeded demonstration workspace (`@demo`) so reviewers can explore the dashboard without creating an account. When `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are omitted during local development, [`src/lib/supabase.ts`](./src/lib/supabase.ts) transparently switches to an in-browser simulator whose changes are not persisted to a remote Postgres database.
* **Serverless vs. Express Feature Parity:** On Vercel, `vercel.json` routes `/api/og` and `/api/generate-description` to standalone serverless functions inside [`api/`](./api). Express-only routes in [`server.ts`](./server.ts)—specifically server-side HTML meta-tag injection for `/:username`, Satori OG rendering, and `/api/discover` with 12-hour in-memory caching—run in full when self-hosted with `npm run build && npm run start`.
* **Secrets and Client Isolation:** `GEMINI_API_KEY` is read exclusively server-side and is never bundled into the browser JavaScript output. Only the intentionally public Supabase project URL and anonymous/publishable key are exposed via `VITE_*` variables, protected by Postgres Row Level Security (RLS) policies defined in [`supabase/schema.sql`](./supabase/schema.sql).

---

## Table of Contents

1. [Overview](#overview)
2. [Problem and Solution](#problem-and-solution)
3. [Features](#features)
4. [Screenshots](#screenshots)
5. [Architecture and State Flow](#architecture-and-state-flow)
6. [Database Schema and RLS](#database-schema-and-rls)
7. [Tech Stack](#tech-stack)
8. [Project Structure](#project-structure)
9. [Getting Started](#getting-started)
10. [Environment Variables](#environment-variables)
11. [API Reference](#api-reference)
12. [Security and Privacy](#security-and-privacy)
13. [Design Challenges and Solutions](#design-challenges-and-solutions)
14. [Known Limitations](#known-limitations)
15. [Roadmap](#roadmap)
16. [Troubleshooting](#troubleshooting)
17. [Contributing](#contributing)
18. [License](#license)

---

## Overview

**LinkNest** is a self-owned alternative to commercial link-in-bio platforms like Linktree, engineered as a real full-stack application with persistent Postgres storage, user authentication, and database-enforced Row Level Security (RLS) via **Supabase**. Instead of relying on hardcoded static JSON arrays, LinkNest separates the experience into two clearly bounded surfaces: an open, fast-loading **public profile page (`/:username`)** that anyone can browse, share, and scan without logging in, and a protected **admin dashboard (`/admin`)** where the owner manages links, schedules, theme customization, QR standees, password protection, and event-level analytics.

The project was **vibe-coded in [Google AI Studio](https://ai.studio) using Gemini** from a structured Product Requirements Document (PRD) that specified the route guards, Postgres schema, RLS policies, anonymous RPC counters, and dynamic social preview pipeline. Beyond core link management, LinkNest ships with an AI copywriting endpoint powered by Gemini structured JSON output (with a domain-aware heuristic fallback), a Google Search grounded **Discover** tab with prompt-injection sanitization and 12-hour server-side caching, a bot-aware broken-link checker, RFC-4180 CSV analytics export, a first-time setup wizard, and an in-browser local simulator so the entire UI stays explorable even without Supabase credentials configured.

This repository sits alongside **[WishBox](https://github.com/viochris/wishbox-birthday-card)** and **[ForeverCard](https://github.com/viochris/forevercard-anniversary)** in a personal portfolio series exploring applied AI-assisted software engineering outside of my primary focus areas (Data Science, NLP, and GenAI/LLM agent systems). Unlike those stateless celebration cards, LinkNest demonstrates end-to-end persistence, authentication boundaries, serverless/Express deployment patterns, and database security design.

---

## Problem and Solution

Standard link-in-bio services lock useful features—scheduling, custom themes, click analytics, dynamic social cards, and QR export—behind monthly subscriptions, while static GitHub-hosted clones require editing source code and redeploying every time a URL changes. LinkNest was designed to solve both sets of limitations in a single self-owned, Supabase-backed platform.

| Problem | How LinkNest Solves It |
|---|---|
| **Static bio pages require code edits for every link change.** Adding, reordering, or pausing a single link normally forces a Git commit and full redeploy. | Authenticated owners manage everything from `/admin` with drag-and-drop reordering, featured toggles, three lifecycle states (`Live`, `Hidden`, `Archived`), and scheduled `start_date` / `end_date` visibility windows backed directly by Postgres. |
| **Generic SPA links render blank previews on WhatsApp, Telegram, or X.** Social crawlers do not execute client-side JavaScript, so per-profile titles and images disappear. | [`server.ts`](./server.ts) injects profile-specific `<title>`, description, Open Graph, and Twitter Card meta tags straight into the HTML response, while `/api/og` generates dynamic `1200×630` preview cards with Satori or SVG fallback. |
| **Writing punchy microcopy for every link is tedious.** Owners often paste bare URLs or inconsistent one-liners that reduce click-through rates. | One click inside `AddEditLinkModal.tsx` scrapes the destination page's Open Graph metadata and asks Gemini for structured JSON copy (primary description plus three tone variants), falling back seamlessly to domain-aware copy for GitHub, LinkedIn, Kaggle, X, Instagram, Medium, and YouTube. |
| **Public click counters expose unsafe database write permissions.** Letting anonymous visitors run `UPDATE` directly on `profiles` or `links` invites tampering. | Anonymous view and click telemetry runs exclusively through two `SECURITY DEFINER` Postgres RPCs (`increment_view_count` and `increment_link_click`), keeping RLS policies locked tightly to authenticated owners while still logging granular rows in `link_clicks`. |
| **Stale or bot-blocked URLs silently degrade profile quality.** Automated `HEAD` checks often falsely flag working sites that return `401`, `403`, or `429`. | The dashboard's broken-link checker retries with `GET` when needed and distinguishes genuinely dead URLs (`404`, `410`, `5xx`) from bot-restricted pages so owners get accurate feedback. |
| **Full-stack repos are hard for reviewers to evaluate without credentials.** Requiring every visitor to provision Supabase and Gemini keys creates immediate friction. | **Try Demo Account (Guest Mode)** opens a pre-seeded `@demo` workspace immediately, and missing Supabase environment variables automatically activate the in-browser local simulator seeded with `@silvio` and `@demo`. |

---

## Features

### Public Profile Page (`/:username`)

* **Fully Themeable Bio Hub:** Renders the owner's avatar, display name, `@username`, bio, social icon strip, and ordered active links using the owner's saved JSONB theme configuration (background preset, button geometry, accent color, surface colors, and typography). Featured links receive subtle emphasis glow styling, while scheduled links appear automatically only inside their configured `start_date` and `end_date` window.
* **Google Search Powered Discover Tab:** An optional second tab powered by Gemini's Google Search grounding tool surfaces trending articles and resources related to the owner's bio. Before querying, bio text is stripped of URLs, emails, emoji, and prompt-injection trigger words and trimmed into a concise search query. Results are cached server-side for 12 hours per profile with request coalescing to avoid duplicate upstream searches, concurrent requests are rate-limited, and a curated fallback list keeps the tab useful whenever no Gemini key is set or search returns nothing.
* **Optional Password Protection Gate:** Profile owners can lock their public page behind a password directly from the dashboard settings, displaying a dedicated `PasswordGate` screen to visitors until the correct secret is entered.
* **Dynamic Open Graph & Social Previews:** Unlike client-only SPAs whose social cards appear blank on WhatsApp, Telegram, or X, `server.ts` intercepts `/:username` requests, queries Supabase server-side, and injects accurate `<title>`, description, `og:image`, and Twitter Card meta tags directly into the HTML response. Dynamic preview images (`1200×630`) are served from `/api/og` using **Satori** (with SVG fallback in Express) and an SVG serverless handler in [`api/og.ts`](./api/og.ts) on Vercel.
* **Public Sharing & QR Download:** Visitors can copy the profile link, open the share modal, or generate and download a crisp QR code directly from the public page header.

### Admin Dashboard (`/admin`, behind Supabase Auth)

* **ID-Safe Link Management (`ManageLinksTab.tsx`):** Create, edit, delete, toggle featured status, schedule visibility windows, and reorder links using drag-and-drop or directional arrow buttons. Every mutation targets the row strictly by its Postgres UUID `id` (never by array index), prompts for inline confirmation before deleting, and re-fetches authoritative state from Supabase if any write fails so the UI cannot silently diverge from the database.
* **Three Distinct Link Lifecycle States:** Every link belongs to one of three filterable states shown with live counts:
  * **Live:** Active and visible on the public profile page (provided today falls within its optional `start_date` / `end_date` window).
  * **Hidden:** Temporarily paused and hidden from visitors while intended to be re-enabled soon—for example a seasonal campaign or link currently under revision.
  * **Archived:** Also hidden from the public page, but reserved for completed projects or legacy campaigns kept purely for historical record-keeping rather than outright deletion.
* **AI-Generated Link Descriptions (`AddEditLinkModal.tsx`):** While adding or editing a link, one click sends the title and URL to `/api/generate-description`, which scrapes the destination's Open Graph/meta tags and asks Gemini for a concise primary description plus three tone variants (*Punchy & Direct*, *Value-Driven*, *Engaging & Modern*) using structured JSON output. When `GEMINI_API_KEY` is missing or the request fails, a domain-aware heuristic generator supplies tailored copy for GitHub, LinkedIn, Kaggle, X, Instagram, Medium, YouTube, and portfolio sites so the button always returns a helpful suggestion.
* **Bot-Aware Broken-Link Checker:** Checks destination URLs using a `HEAD` request with a `GET` fallback and distinguishes genuinely dead links (`404`, `410`, `5xx`) from sites that simply restrict automated crawlers (`401`, `403`, `429`), preventing false-positive warnings on valid social or documentation links.
* **Appearance & Live Phone Preview (`ProfileThemeTab.tsx`):** Adjust background presets, button rounding, accent colors, fonts, Discover tab visibility, and password protection while inspecting instant changes inside a docked `PhonePreview` frame.
* **Event-Level Analytics & CSV Export (`AnalyticsTab.tsx`):** Displays total profile views, total link clicks, top-performing link, and a responsive Recharts breakdown backed by the `link_clicks` event log table rather than a single opaque integer counter. Both top and bottom **Export Analytics** buttons generate an identical RFC-4180 CSV file with a UTF-8 BOM for clean opening in Excel or Google Sheets.
* **QR Code Studio & Onboarding Wizard:** Generates downloadable QR codes and printable standee layouts (`QrCodeTab.tsx`), exposes a prominent **"Your Public Page"** copy/share bar at the top of the dashboard, and guides newly registered accounts through picking a display name, bio, and avatar via `SetupWizardModal.tsx`.

### Authentication, Demo Mode & Resilient Fallback

* **Session-Synced Route Guards (`src/App.tsx`):** The root route (`/`) shows the marketing `LandingPage` to logged-out visitors and redirects authenticated owners straight to `/admin`. Conversely, `/admin` and `/dashboard` redirect unauthenticated visitors to `/admin/login`.
* **One-Click Guest Demo Mode:** Clicking **Try Demo Account (Guest Mode)** on `/admin/login` signs into a pre-seeded demo workspace with sample links and click metrics so reviewers can test every dashboard tab immediately without registering.
* **Zero-Config Local Simulator:** When `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` are absent, [`src/lib/supabase.ts`](./src/lib/supabase.ts) transparently switches to an in-browser simulator seeded with `@silvio` and `@demo` profiles so local exploration works without provisioning external services.

---

## Screenshots

### Public Profile & Admin Authentication

| Public Profile (`/@silvio`) | Admin Sign In (`/admin/login`) |
|:---:|:---:|
| ![LinkNest public profile page for Silvio showing avatar, bio, social icons, Links/Discover tabs, and featured link](img/02-public-profile.png) | ![LinkNest Admin Sign In page with Log In/Create Account toggle and Try Demo Account button](img/03-admin-login.png) |
| Publicly accessible bio hub featuring avatar ring, social icon strip, `Links` / `Discover` tab switcher, featured link glow, and quick QR/share triggers. | Supabase Auth entry screen supporting email/password login, account registration, password reset, and one-click guest demo access. |

### Admin Dashboard & Mobile Profile

| Admin Dashboard (`/admin` — Demo Mode) | Mobile Profile (`390×844`) |
|:---:|:---:|
| ![LinkNest Admin Dashboard showing Your Public Page bar, live stats, Supabase RLS badge, filter pills, and link cards](img/04-demo-dashboard.png) | <img src="img/05-mobile-profile.png" alt="LinkNest responsive mobile public profile layout" width="240" /> |
| Authenticated management view with shareable URL bar, live link/click counters, `Links` / `Profile & Theme` / `Analytics` / `QR Code` tabs, and `Live` / `Hidden` / `Archived` filters. | Responsive mobile profile layout preserving quick actions, social icons, `Links` / `Discover` tabs, and full-width touch-friendly link cards. |

---

## Architecture and State Flow

### System Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (Client)"]
        SPA["React 19 SPA<br/>(React Router v7 + Tailwind v4)"]
        SIM["Local Simulator Fallback<br/>(when Supabase env unset)"]
        SPA -.->|"No env vars"| SIM
    end

    subgraph Backend["Express Server / Vercel Serverless"]
        SSR["server.ts<br/>SSR Meta Injection & /api/discover"]
        API_DESC["/api/generate-description<br/>Metadata Scrape + Fallback"]
        API_OG["/api/og<br/>Satori / SVG 1200×630"]
    end

    subgraph External["Cloud Services"]
        SUPA[("Supabase<br/>Postgres + RLS + Auth + Storage")]
        GEM["Google Gemini API<br/>(JSON Schema + Search Grounding)"]
    end

    SPA -->|"Auth, CRUD, RPC Counters"| SUPA
    SPA -->|"POST /api/generate-description"| API_DESC
    SPA -->|"GET /api/discover"| SSR
    SPA -->|"GET /api/og"| API_OG
    SSR -->|"Server Profile Query"| SUPA
    SSR -->|"Google Search Grounding"| GEM
    API_DESC -->|"Structured Copy"| GEM
```

Notice the dual deployment pattern: `vercel.json` routes `/api/(.*)` directly to the serverless files inside [`api/`](./api) (`api/og.ts` and `api/generate-description.ts`) and serves the Vite SPA for all page routes, while running [`server.ts`](./server.ts) locally or on a Node.js host activates full Express SSR meta-tag injection, Satori OG rendering, and `/api/discover` caching with request coalescing.

### Component & Route State Flow

```mermaid
flowchart TB
    App["App.tsx<br/>currentUser · authLoading<br/>Supabase Auth Listener"]
    Landing["LandingPage.tsx<br/>Route: / (Logged Out)"]
    Login["AdminLoginPage.tsx<br/>Route: /admin/login"]
    AdminRoute["AdminDashboardRoute.tsx<br/>Route: /admin (Protected)"]
    PublicRoute["PublicProfileRoute.tsx<br/>Route: /:username"]
    Dashboard["AdminDashboard.tsx<br/>Your Public Page · Tab Shell"]
    LinksTab["ManageLinksTab.tsx<br/>CRUD · DnD · Broken-Link Check"]
    LinkModal["AddEditLinkModal.tsx<br/>AI Copywriting Trigger"]
    ThemeTab["ProfileThemeTab.tsx<br/>Theme · Discover · Password"]
    AnalyticsTab["AnalyticsTab.tsx<br/>Recharts + RFC-4180 CSV"]
    QrTab["QrCodeTab.tsx<br/>QR & Printable Standee"]
    Wizard["SetupWizardModal.tsx<br/>First-Time Onboarding"]
    PubPage["PublicProfilePage.tsx<br/>Theme, Bio, Links & QR"]
    Discover["DiscoverTab.tsx<br/>Sanitized AI Search Feed"]
    Gate["PasswordGate.tsx<br/>Locked Profile Guard"]
    SupaLib["src/lib/supabase.ts<br/>Client + Local Simulator"]

    App --> Landing
    App --> Login
    App --> AdminRoute
    App --> PublicRoute
    App --> SupaLib

    Login -->|"onLoginSuccess"| App
    AdminRoute -->|"onLogoutSuccess"| App
    AdminRoute --> Dashboard
    Dashboard --> LinksTab
    Dashboard --> ThemeTab
    Dashboard --> AnalyticsTab
    Dashboard --> QrTab
    Dashboard --> Wizard
    LinksTab --> LinkModal

    PublicRoute --> PubPage
    PubPage --> Discover
    PubPage --> Gate
```

### Public Profile, Dynamic OG & AI Copywriting Lifecycle

```mermaid
sequenceDiagram
    actor Visitor
    actor Owner
    participant Server as Express / Vercel API
    participant Supa as Supabase (Postgres + RLS)
    participant Gemini as Google Gemini API

    Visitor->>Server: GET /:username (Browser or Crawler)
    Server->>Supa: SELECT profile + active links count
    Server-->>Visitor: HTML with injected OG/Twitter meta + /api/og URL
    Visitor->>Supa: RPC increment_view_count(p_profile_id)
    Visitor->>Supa: Click link → RPC increment_link_click(p_link_id)
    Note over Supa: SECURITY DEFINER updates counters & inserts link_clicks row

    Owner->>Server: POST /api/generate-description (title, url)
    Server->>Server: Scrape target URL Open Graph & meta tags
    alt GEMINI_API_KEY configured
        Server->>Gemini: Prompt with JSON responseSchema (primary + 3 tones)
        Gemini-->>Server: Structured copy + suggested icon & category
    else Missing key or upstream failure
        Server->>Server: Domain-aware heuristic fallback (GitHub, Kaggle, LinkedIn, etc.)
    end
    Server-->>Owner: Return description & tone alternatives
```

---

## Database Schema and RLS

All database tables, indexes, Row Level Security rules, RPC functions, and storage policies are defined in [`supabase/schema.sql`](./supabase/schema.sql):

| Table / Object | Purpose | Access Policy (RLS / Security) |
|---|---|---|
| `public.profiles` | Stores `user_id` (FK → `auth.users`), unique `username`, `display_name`, `bio`, `avatar_url`, JSONB `theme`, and `view_count`. | **Public `SELECT`**, owner-only `INSERT` / `UPDATE` / `DELETE` (`auth.uid() = user_id`). |
| `public.links` | Stores `profile_id` (FK → `profiles`), `title`, `url`, `icon`, `category`, `description`, `position`, `is_active`, `is_featured`, `start_date`, `end_date`, `click_count`, and `last_clicked_at`. | **Public `SELECT`** restricted strictly to `is_active = true` within `[start_date, end_date]`; owners see and manage all links. |
| `public.social_icons` | Stores ordered social platform icons linked to each `profile_id`. | **Public `SELECT`**, owner-only `INSERT` / `UPDATE` / `DELETE`. |
| `public.link_clicks` | Append-only event log (`link_id`, `profile_id`, `clicked_at`, `user_agent`, `referrer`) powering time-series charts and CSV exports. | **Owner-only `SELECT`**; anonymous writes flow exclusively through the `SECURITY DEFINER` RPC below. |
| `increment_view_count(UUID)` | Safely increments `profiles.view_count` for anonymous profile visits. | `SECURITY DEFINER` PL/pgSQL function — avoids granting public `UPDATE` rights on `profiles`. |
| `increment_link_click(UUID)` | Increments `links.click_count`, updates `last_clicked_at`, and appends a row to `link_clicks`. | `SECURITY DEFINER` PL/pgSQL function — keeps click telemetry atomic and tamper-resistant. |
| `storage.buckets ('avatars')` | Public bucket for uploaded profile avatars. | Public `SELECT` on `avatars`; authenticated users can `INSERT`. |

---

## Tech Stack

| Category | Technology | Version | Purpose |
|---|---|---|---|
| **UI & Routing** | [React](https://react.dev/) / [React Router](https://reactrouter.com/) | `^19.0.1` / `^7.18.3` | Component architecture and client-side routing (`/`, `/admin`, `/admin/login`, `/:username`) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | `~5.8.2` | End-to-end static typing across frontend, server, and serverless functions |
| **Styling & Motion** | [Tailwind CSS](https://tailwindcss.com/) / [Motion](https://motion.dev/) | `^4.1.14` / `^12.23.24` | Responsive dark UI, themeable link surfaces, and smooth transitions |
| **Backend & Database** | [Supabase](https://supabase.com/) (`@supabase/supabase-js`) | `^2.116.0` | Postgres, Auth, Row Level Security, RPC analytics, and Avatar Storage |
| **AI Copy & Search** | [`@google/genai`](https://www.npmjs.com/package/@google/genai) | `^2.4.0` | Gemini structured JSON descriptions and Google Search grounded Discover tab |
| **OG Image Rendering** | [Satori](https://github.com/vercel/satori) / `@resvg/resvg-js` | `^0.33.4` / `^2.6.2` | Dynamic `1200×630` Open Graph image generation with SVG fallback |
| **Charts & QR Codes** | [Recharts](https://recharts.org/) / [`qrcode`](https://www.npmjs.com/package/qrcode) | `^3.10.1` / `^1.5.4` | Responsive click analytics charts and downloadable QR standees |
| **Meta Tags & Export** | `react-helmet-async` / `html2canvas` | `^3.0.0` / `^1.4.1` | Client-side meta tags, visual previews, and custom RFC-4180 CSV export |
| **Server & Bundling** | [Express](https://expressjs.com/) / [Vite](https://vite.dev/) / `esbuild` | `^4.21.2` / `^6.2.3` / `^0.25.0` | Local dev server, API routes, SSR meta injection, and production builds |
| **Hosting** | [Vercel](https://vercel.com/) | — | Static SPA delivery plus serverless `/api/og` and `/api/generate-description` |

---

## Project Structure

```text
linknest-link-in-bio/
├── api/
│   ├── og.ts                        # Vercel serverless SVG Open Graph image generator
│   └── generate-description.ts      # Vercel serverless AI description + heuristic fallback
├── supabase/
│   └── schema.sql                   # Tables, indexes, RLS policies, RPC functions & storage bucket
├── public/
│   ├── avatar-silvio.png            # Default profile avatar asset
│   └── icon.svg                     # App favicon/icon
├── src/
│   ├── components/
│   │   ├── landing/
│   │   │   └── LandingPage.tsx      # Marketing landing page for logged-out visitors at "/"
│   │   ├── auth/
│   │   │   ├── AdminLoginPage.tsx   # Login, sign-up, password reset & guest demo button
│   │   │   └── AdminAuthModal.tsx   # Inline authentication modal variant
│   │   ├── common/                  # Logo, MetaTags, ShareProfileModal, SupabaseStatusModal
│   │   ├── public/
│   │   │   ├── PublicProfilePage.tsx# Themeable public bio page with Links/Discover tabs
│   │   │   ├── DiscoverTab.tsx      # Google Search grounded trending content feed
│   │   │   ├── PasswordGate.tsx     # Gate screen for password-protected profiles
│   │   │   ├── LinkButton.tsx       # Link card with click-tracking trigger
│   │   │   ├── SocialIconRow.tsx    # Social platform icon row
│   │   │   └── PublicQrCard.tsx     # Public downloadable QR code card
│   │   └── dashboard/
│   │       ├── AdminDashboard.tsx   # Dashboard shell, "Your Public Page" bar & tab navigation
│   │       ├── ManageLinksTab.tsx   # Link CRUD, drag-and-drop reorder & broken-link checker
│   │       ├── AddEditLinkModal.tsx # Add/edit modal with AI description generator
│   │       ├── ProfileThemeTab.tsx  # Theme, Discover toggle & password protection settings
│   │       ├── AnalyticsTab.tsx     # KPI cards, chart wrapper & dual CSV export buttons
│   │       ├── ClickAnalyticsChart.tsx # Recharts per-link click chart
│   │       ├── PhonePreview.tsx     # Live phone-sized public profile preview
│   │       ├── QrCodeTab.tsx        # QR code generator & printable standee tab
│   │       └── SetupWizardModal.tsx # First-time onboarding wizard
│   ├── routes/
│   │   ├── PublicProfileRoute.tsx   # Route wrapper for "/:username"
│   │   └── AdminDashboardRoute.tsx  # Route wrapper for "/admin"
│   ├── lib/
│   │   ├── supabase.ts              # Supabase client + in-browser local simulator fallback
│   │   ├── gemini.ts                # Client helper calling /api/generate-description
│   │   ├── csvExport.ts             # RFC-4180 CSV exporter with UTF-8 BOM
│   │   └── linkMetadata.ts / profileFetcher.ts / urlValidator.ts / og.ts / domainIcons.ts
│   ├── types/index.ts               # Shared TypeScript interfaces
│   └── App.tsx                      # Route definitions & Supabase Auth synchronization
├── server.ts                        # Express server: SSR meta injection, Satori OG, Discover & AI APIs
├── vercel.json                      # Vercel rewrites mapping /api/* and SPA fallback
├── package.json                     # Dependencies and npm scripts
├── tsconfig.json                    # TypeScript configuration
└── vite.config.ts                   # Vite build configuration
```

---

## Getting Started

### Prerequisites

* **[Node.js](https://nodejs.org/)** v18 or newer (`npm` included; `bun install` also works via `bun.lock`).
* **Supabase Project *(optional)*:** Required for real multi-user persistence and authentication. Without it, LinkNest runs cleanly against its built-in in-browser simulator seeded with `@silvio` and `@demo`.
* **Gemini API Key *(optional)*:** Unlocks live AI-generated link descriptions and the Discover tab's Google Search grounding; both degrade gracefully to tailored fallbacks when omitted.

### Installation & Local Development

```bash
# 1. Clone the repository
git clone https://github.com/viochris/linknest-link-in-bio.git
cd linknest-link-in-bio

# 2. Install dependencies
npm install

# 3. Create .env.local with your keys (optional for UI exploration)

# 4. Start the Express + Vite development server
npm run dev
```

Open **http://localhost:3000** in your browser. To configure a real Supabase backend, paste the contents of [`supabase/schema.sql`](./supabase/schema.sql) into your Supabase project's **SQL Editor** and run it once.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts `server.ts` via `tsx` with Vite HMR middleware on port `3000`. |
| `npm run build` | Builds the Vite frontend and bundles `server.ts` into `dist/server.cjs` via `esbuild`. |
| `npm run start` | Launches the production Express server (`node dist/server.cjs`). |
| `npm run preview` | Previews the static client build locally via Vite. |
| `npm run lint` | Runs TypeScript type-checking (`tsc --noEmit`). |
| `npm run clean` | Deletes `dist` and `server.js` build artifacts. |

---

## Environment Variables

Create a `.env.local` file (git-ignored) at the project root for local development, or configure the same keys under **Settings → Environment Variables** on Vercel:

```bash
VITE_SUPABASE_URL="your-supabase-project-url"
VITE_SUPABASE_ANON_KEY="your-supabase-anon-or-publishable-key"
GEMINI_API_KEY="your-gemini-api-key"
APP_URL="https://your-deployed-domain.com"
```

* **`VITE_SUPABASE_URL` & `VITE_SUPABASE_ANON_KEY`:** Connect the client (and `server.ts` metadata lookup) to Supabase. When omitted, `src/lib/supabase.ts` falls back automatically to the in-browser local simulator.
* **`GEMINI_API_KEY`:** Read strictly server-side (never bundled into client JS). Enables live AI copywriting on `/api/generate-description` and Google Search grounding on `/api/discover`.
* **`APP_URL`:** Optional origin used to build canonical links and absolute `og:image` URLs. When omitted, `server.ts` derives the origin dynamically from `x-forwarded-proto` / `x-forwarded-host` headers.

---

## API Reference

LinkNest exposes four HTTP endpoints across [`server.ts`](./server.ts) (Express / standalone Node.js) and [`api/`](./api) (Vercel serverless functions).

### `GET /api/health`

Lightweight readiness endpoint exposed by `server.ts` for uptime verification and deployment smoke checks without querying Supabase or Gemini.

```json
{ "status": "ok" }
```

### `POST /api/generate-description`

Implemented in both [`api/generate-description.ts`](./api/generate-description.ts) (Vercel) and `server.ts` (Express). Accepts a link's `title` and `url`, scrapes destination Open Graph/meta tags, and requests structured JSON copy from Gemini when `GEMINI_API_KEY` is present. When the key is omitted or the upstream call fails, a domain-aware heuristic generator produces tailored copy so the dashboard never surfaces a hard error.

**Response shape**

```json
{
  "description": "Explore open-source repositories, developer tools, and code architecture.",
  "alternatives": [
    { "tone": "Punchy & Direct", "text": "Production-ready source code repositories and developer tools." },
    { "tone": "Value-Driven", "text": "Inspect active code contributions and open-source software libraries." },
    { "tone": "Engaging & Modern", "text": "Explore open-source repositories, developer tools, and code architecture." }
  ],
  "suggestedIcon": "github",
  "suggestedCategory": "Projects"
}
```

### `GET /api/discover`

Implemented in [`server.ts`](./server.ts). Reads query parameters `username` (default `'silvio'`) and optional `refresh=true|1`. Looks up the profile, respects `show_discover_tab === false`, checks a 12-hour in-memory cache (`DISCOVER_CACHE_TTL_MS`), coalesces concurrent in-flight requests per username (`discoverInFlight`), extracts sanitized keywords from the owner's bio, and queries Gemini with Google Search grounding. If search returns zero items or no API key is configured, it returns a curated fallback list of developer resources.

### `GET /api/og`

Implemented in [`api/og.ts`](./api/og.ts) (SVG `1200×630` response on Vercel) and `server.ts` (Satori rendering with SVG fallback in Express). Reads `username`, `name`, `bio`, `accent`, `links`, and optional `avatar` query parameters to generate a branded, XML-escaped social preview card showing the owner's display name, handle, bio excerpt, verified badge, and active link count.

---

## Security and Privacy

| Security Area | Implementation Details |
|---|---|
| **Row Level Security (RLS)** | Every table (`profiles`, `links`, `social_icons`, `link_clicks`) enables Postgres RLS in [`supabase/schema.sql`](./supabase/schema.sql). Anonymous visitors can only read profiles, social icons, and active links inside `[start_date, end_date]`; mutations strictly require `auth.uid()` ownership. |
| **Tamper-Resistant RPC Telemetry** | Anonymous visitors never hold `UPDATE` privileges on `profiles` or `links`, nor `INSERT` rights on `link_clicks`. Counters and click-event logs update exclusively inside `SECURITY DEFINER` PL/pgSQL functions (`increment_view_count` and `increment_link_click`). |
| **Server-Side API Key Isolation** | `GEMINI_API_KEY` is read solely inside server/serverless code (`server.ts` and `api/generate-description.ts`) and never enters Vite's `VITE_*` client bundle. |
| **Prompt-Injection Sanitization** | Before `/api/discover` passes bio keywords to Gemini Google Search grounding, `extractSanitizedBioKeywords()` strips URLs, email addresses, emoji, and known prompt-injection trigger words and caps query length. |
| **XML/HTML Escaping on OG Cards** | Dynamic meta-tag injection in `server.ts` and SVG generation in `api/og.ts` escape `&`, `<`, `>`, `"`, and `'` on all user-supplied fields (`name`, `bio`, `username`) to prevent markup or XSS injection. |
| **Safe Storage Upload Policy** | The `avatars` Supabase Storage bucket grants public `SELECT` access for displaying profile photos while restricting `INSERT` operations to authenticated users (`auth.role() = 'authenticated'`). |

---

## Design Challenges and Solutions

| # | Engineering Challenge | Implemented Solution |
|---|---|---|
| 1 | **Deleting or reordering links without index-mismatch bugs** | Every CRUD and reorder action in `ManageLinksTab.tsx` targets database rows strictly by Postgres UUID `id`, confirms deletion inline, and re-fetches authoritative state from Supabase if any write errors. |
| 2 | **Enabling anonymous analytics without weakening RLS** | Wrapped view/click increments and `link_clicks` event logging inside two `SECURITY DEFINER` Postgres functions so public visitors never receive direct table write privileges. |
| 3 | **Rich social link previews on a React SPA** | Intercepted `/:username` in `server.ts` to inject dynamic `<title>`, Open Graph, and Twitter Card meta tags directly into server HTML, paired with `/api/og` generating `1200×630` preview cards. |
| 4 | **Preventing duplicate Gemini Search calls on Discover** | Added a 12-hour per-profile cache (`discoverCache`) plus in-flight promise coalescing (`discoverInFlight`) so concurrent visitors trigger at most one upstream grounding search. |
| 5 | **Avoiding false positives in broken-link checks** | Implemented `HEAD` with `GET` fallback and explicitly separated genuinely dead responses (`404`, `410`, `5xx`) from bot-protected sites (`401`, `403`, `429`). |
| 6 | **Graceful UX when API keys or Supabase env vars are missing** | Added domain-aware heuristic copywriting fallbacks in `api/generate-description.ts`, curated Discover fallbacks in `server.ts`, and an in-browser local simulator inside `src/lib/supabase.ts`. |
| 7 | **Spreadsheet-safe analytics exports** | Built a custom RFC-4180 compliant CSV exporter with a UTF-8 BOM in `src/lib/csvExport.ts`, accessible from both the top and bottom of `AnalyticsTab.tsx`. |

---

## Known Limitations

* **Express-only `/api/discover` and SSR meta injection on Vercel:** While `vercel.json` routes `/api/og` and `/api/generate-description` to standalone files in [`api/`](./api), there is currently no `api/discover.ts` serverless wrapper. Full Discover endpoint execution, Satori rendering, and server-side HTML meta rewriting run when self-hosted via `server.ts`.
* **In-memory Discover cache resets on restart:** `discoverCache` and `discoverInFlight` live in Node.js process memory rather than Redis or Postgres, so cached entries clear on redeployment or restart.
* **Client-side simulator is ephemeral:** When running without Supabase credentials, the fallback simulator keeps data in browser state for exploration rather than a shared remote database.
* **Single-level password gate:** Optional profile password protection is designed for lightweight casual sharing rather than enterprise-grade confidential access control.
* **No automated test suite yet:** Verification currently relies on strict TypeScript compilation (`npm run lint`), production build checks (`npm run build`), and manual testing across public and admin flows.

---

## Roadmap

### Completed

- [x] Supabase Postgres schema, Row Level Security policies, `avatars` Storage bucket, and `SECURITY DEFINER` RPC analytics functions
- [x] Public profile page (`/:username`) with custom themes, featured links, date scheduling, QR download, and optional password gate
- [x] Protected admin dashboard (`/admin`) with ID-safe CRUD, drag-and-drop reorder, `Live`/`Hidden`/`Archived` states, setup wizard, and live phone preview
- [x] AI link copywriting with structured JSON output + domain-aware heuristic fallback
- [x] Google Search grounded **Discover** tab with bio sanitization, 12-hour caching, and request coalescing
- [x] Dynamic `1200×630` Open Graph previews (`/api/og`), bot-aware broken-link checker, and RFC-4180 CSV analytics export
- [x] One-click guest demo mode and zero-config in-browser local simulator

### Planned

- [ ] **Serverless `/api/discover` wrapper (`api/discover.ts`):** Bring live Discover endpoint parity directly onto Vercel serverless deployments alongside `api/og.ts` and `api/generate-description.ts`.
- [ ] **Shared Persistent Cache:** Move Discover caching from in-memory `Map` storage to Redis or a Supabase table so cached results survive restarts and scale across instances.
- [ ] **Automated Unit & E2E Tests:** Cover URL validation, heuristic copy fallback, CSV escaping, RLS policy boundaries, and admin drag-and-drop link management.
- [ ] **Time-Range Filtering on Analytics:** Add quick `7d`, `30d`, and `All Time` selectors directly above `ClickAnalyticsChart.tsx`.
- [ ] **Custom Domains & Verification:** Support attaching custom apex/subdomain hostnames to individual creator profiles.

---

## Troubleshooting

| Issue | Likely Cause & Fix |
|---|---|
| App shows sample `@silvio` / `@demo` data instead of your Postgres rows | `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` is missing or malformed in `.env.local` (or Vercel Environment Variables). Verify both values start with `https://` / valid key format and rebuild. |
| AI description returns generic platform copy instead of Gemini output | `GEMINI_API_KEY` is not set server-side or the upstream call hit quota. The endpoint intentionally falls back to domain-aware heuristic copy so the UI never crashes. |
| Clicking a link does not increment analytics in Supabase | Ensure [`supabase/schema.sql`](./supabase/schema.sql) has been executed completely in the Supabase SQL Editor so `link_clicks` and the `increment_link_click` RPC function exist. |
| Avatar upload fails for logged-in owner | Confirm the `avatars` storage bucket and its `INSERT` policy from section 7 of `supabase/schema.sql` were created inside your Supabase project. |
| `npm start` fails after cloning | Run `npm run build` first so Vite compiles the client bundle and `esbuild` outputs `dist/server.cjs`. |

---

## Contributing

Contributions, bug reports, and documentation improvements are welcome:

1. Fork the repository and create a branch (`git checkout -b feature/your-feature`).
2. Run `npm run lint && npm run build` to confirm TypeScript types and both client/server bundles succeed cleanly.
3. Commit with a clear message describing *what* changed and *why*, then open a pull request.

Report bugs or suggest features in the [issue tracker](https://github.com/viochris/linknest-link-in-bio/issues).

---

## Deployment Notes

The live demo runs on **Vercel** (`vercel.json` rewrites `/api/(.*)` to `/api/$1` and all non-asset routes to `/index.html`):
* `/api/generate-description` and `/api/og` map directly to [`api/generate-description.ts`](./api/generate-description.ts) and [`api/og.ts`](./api/og.ts).
* When self-hosting with `npm run build && npm run start`, Express (`server.ts`) additionally handles server-side HTML meta-tag injection for `/:username`, Satori-based OG rendering, and the `/api/discover` endpoint (with 12-hour per-profile caching and request coalescing).

---

## License

This project is available for personal reference and learning purposes. Feel free to fork it and adapt it for your own link-in-bio setup.

---

<div align="center">

**Made with 🔗 and vibe coding**

[Live Demo](https://linknest-link-in-bio.vercel.app/) · [Report an Issue](https://github.com/viochris/linknest-link-in-bio/issues)

</div>
