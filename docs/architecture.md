# Architecture notes

A deeper look at a few decisions behind the Gruhome Staff Portal.

## Why three datastores

| Store | Holds | Why there |
|---|---|---|
| **Notion** | Leads, Projects, Tasks | The owner already lives in Notion and edits these directly. The app reads/writes the same databases so both views stay in sync — no second source of truth to reconcile. |
| **Cloudflare D1** (SQLite) | Staff allowlist & roles, money approvals, audit log, partners, end-of-day reports, tool links, client-link tokens | Portal-internal data that doesn't belong in the team's Notion, and that would burn Notion's scarce API rate-limit budget if it lived there. Local to the edge, fast, private. |
| **Google Sheets** | Expenses ("daily spends") | The accountant already works in Sheets; expenses land where they're reviewed and exported. |

The alternative — everything in Notion — was rejected because a handful of active staff would exhaust Notion's ~3 requests/second limit and slow the owner's *other* Notion apps.

## Request flow (BFF pattern)

The React SPA never talks to Notion / Sheets / OAuth directly. Every call goes through Cloudflare Pages Functions, which:

1. verify a signed, HttpOnly session cookie (middleware) and attach the role,
2. enforce role + per-record ownership,
3. read through a short-TTL KV cache for list endpoints,
4. translate to the upstream store, and
5. never leak upstream error text to the client.

Secrets (Notion token, Google keys, session secret) live only in the Functions environment, never in the browser.

## Identity & invariants

People are identified by **email** (immutable), partners by **id**. The display name is a label only. A dedicated pass made this consistent end-to-end: the session name is sourced from the staff allowlist (not the OAuth profile), assignment/scoping match on that canonical name, and any rename cascades automatically across leads, projects, tasks, and the expense sheet. This removed a class of "same person under two names" bugs.

## Money path

```
staff: request payment / quote change  ─▶  approval queue (D1, audited)
accountant/admin: approve              ─▶  atomic claim (no double-apply)
                                       ─▶  write back to Notion (balance / quote)
                                       ─▶  on failure: revert claim to pending
```

## Accessibility

- WCAG AA contrast across the dark theme.
- `color-scheme: dark` so native `<select>` / date pickers render legibly.
- Every form control has an associated label or `aria-label`.
- `prefers-reduced-motion` honored; status is never color-only (every colored signal is paired with text).
