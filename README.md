# Gruhome Staff Portal — Mobile ERP/CRM

> A production, mobile-first, bilingual (EN / हिं) web app that replaced a laptop-bound Notion workspace for a premium home-furnishings retailer in Delhi-NCR (two stores). Designed, built, and shipped solo.

![React](https://img.shields.io/badge/React-19-149ECA)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages%20%2B%20Functions-F38020)
![Notion](https://img.shields.io/badge/Notion-API-000000)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)

> **This is a public case study. The source code is private** — it integrates a live business's CRM, client data, and payment workflow. For a walkthrough see the demo below; happy to do a live code walkthrough in an interview.

---

## The problem

The team ran their CRM in Notion on a laptop they rarely opened. Leads went cold, follow-ups were missed, and quotes were sometimes changed without sign-off. They needed a tool staff would actually use **on a phone, one-handed, in-store, in daylight** — one that still wrote back to the Notion databases the owner already trusted, and that put hard guardrails around money.

## What I built

An installable PWA sitting over the existing Notion databases, with role-based access, an approval flow for money, and a public, login-less order-tracking page for clients.

### Engineering highlights

- **Three-datastore architecture, chosen deliberately.** Notion for the records the owner edits directly (leads, projects, tasks); Cloudflare D1 for portal-internal data (staff/auth, approvals, audit log, partners, EOD, links); Google Sheets for expenses. The split keeps the app fast and stays under Notion's API rate limit instead of routing everything through one store.
- **Read-through KV caching** with a short TTL in front of Notion, so several staff using the app at once never trip the ~3 req/s limit.
- **Money guardrails as visible product.** Staff *request* payments and quote changes; an accountant/admin *applies* them; every decision is written to an audit log. Approvals are concurrency-safe (atomic claim + rollback) so the same payment can't be applied twice.
- **Role-based access + per-record ownership scoping.** Salesman / accountant / admin. A salesman only ever sees their own (or unassigned) leads and projects — enforced consistently on list *and* detail routes.
- **A stable-identity model.** People are keyed by email, partners by id; the human-readable name is just a label. Renaming a staff member or partner cascades automatically across every store, so nothing is ever orphaned.
- **Optimistic UI** on status changes with rollback and clear failure messaging.
- **Accessibility & polish:** WCAG AA contrast, correct `color-scheme` for native controls, full label association, `prefers-reduced-motion`, dark theme tuned for bright showroom lighting.
- **Bilingual by default** (English / हिंदी) for staff who read Hindi more comfortably.

## Architecture

```mermaid
flowchart TD
  U["Staff phone (installable PWA)"] -->|HTTPS| CF
  C["Client (public tracking link)"] -->|token| CF
  subgraph CF["Cloudflare Pages"]
    SPA["React 19 SPA"]
    BFF["Pages Functions (BFF)\nauth · RBAC · rate-limit-aware"]
    KV[("KV — read cache")]
    D1[("D1 — staff, approvals,\naudit, partners, EOD, links")]
  end
  SPA --> BFF
  BFF --> KV
  BFF --> D1
  BFF -->|"leads · projects · tasks"| N["Notion API"]
  BFF -->|"expenses"| GS["Google Sheets"]
  BFF -->|"sign-in"| OA["Google OAuth"]
```

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React 19, Vite, TypeScript (strict), TanStack Query, React Router, PWA / service worker |
| Backend | Cloudflare Pages Functions (BFF), D1 (SQLite), KV (cache) |
| Integrations | Notion API, Google Sheets (service-account JWT, RS256 via Web Crypto), Google OAuth |
| Tooling | Wrangler, Tabler Icons |

## Feature tour

- **Leads pipeline** — staged follow-ups, temperature, dated activity log, site visits.
- **Projects** — stage checklist, the agreed quote (locked behind approval), payments, a generated client tracking link.
- **Tasks** — assign with a due date, overdue/today/upcoming signals, optional link to a lead or project.
- **My Expenses** — staff log spends; admin approves and marks paid; flows to a Google Sheet for the accountant.
- **End-of-day reports**, **referral partners** with lead counts.
- **Client portal** — a public, login-less page a customer opens to track their order (read-only, token is the credential).
- **Admin panel** — staff allowlist + roles, accountant permissions, expense categories, and the in-app tools/links — all editable without a developer.

## Demo

- 📹 Demo video: _add an unlisted Loom/YouTube link (seeded with fake data)_
- 🖥️ Screenshots: see [`/screenshots`](./screenshots)

## My role

Solo across the whole thing: product framing, UX, architecture, implementation, and deployment.
