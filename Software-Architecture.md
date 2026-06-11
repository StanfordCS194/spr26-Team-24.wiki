# Software Architecture

This page documents how Nexa is built, the engineering challenges and risks that
shape the product requirements, and the product assumptions that drive
engineering design and cost. It reflects the live system as of 2026-06-10.

## 1. One-paragraph summary

Nexa is a **mobile-first Progressive Web App (PWA)**. A single Next.js codebase
serves both the UI (React Server + Client Components) and the backend (App
Router route handlers), backed by a Postgres database. The product is one core
loop — **capture → classify → confirm → submit → track** — implemented as four
cooperating systems plus supporting services, deployed serverless on Vercel.

## 2. System diagram

```mermaid
flowchart TD
  subgraph Client["Client — Mobile-first PWA (browser)"]
    UI["Report wizard · Dashboard · Community map · Auth"]
  end

  subgraph Edge["Next.js on Vercel (UI + API route handlers)"]
    API["/api/* route handlers"]
  end

  subgraph Core["Core systems"]
    IN["1 · Input layer\n(photo / text / voice)"]
    CLS["2 · Multi-LLM classifier\n(consensus engine)"]
    ROUTE["3 · Jurisdiction routing\n(GPS + boundary polygons)"]
    SUB["4 · Agent submission\n(API / email / manual-assist)"]
  end

  subgraph Data["State"]
    DB[("Postgres / Neon\nUser · Report · Agency · IssueGroup")]
  end

  subgraph Ext["External services"]
    LLM["OpenAI · Anthropic · Google"]
    WS["OpenAI web_search_preview\n(.gov / .us form lookup)"]
    O311["Open311 / SeeClickFix APIs"]
    RESEND["Resend (email)"]
    STORE["S3 / Cloudflare R2 (images)"]
    PUSH["Web Push · PostHog · Sentry"]
  end

  UI --> API --> IN --> CLS --> ROUTE --> SUB
  CLS --> LLM
  ROUTE --> WS
  SUB --> O311 & RESEND
  API --> DB
  IN --> STORE
  API --> PUSH
```

ASCII fallback (renders everywhere):

```
 Client (PWA)            Next.js on Vercel (UI + /api route handlers)         External
 ────────────           ─────────────────────────────────────────────       ─────────────────────
 Report wizard   ─────▶  1. Input layer (photo / text / voice) ───────────▶  S3 / R2 (image upload)
 Dashboard               2. Multi-LLM classifier (consensus) ─────────────▶  OpenAI · Anthropic · Google
 Community map           3. Jurisdiction routing (GPS + polygons) ────────▶  OpenAI web_search (.gov/.us)
 Auth (JWT/Google)       4. Agent submission ──────────────────────────────▶ Open311 / SeeClickFix · Resend
                            │                                               (web form / phone → manual assist)
                            ▼
                         Postgres (Neon): User · Report · Agency · IssueGroup
                         Cross-cutting: PostHog · Sentry · Web Push · status-polling cron
```

## 3. Core systems

1. **Input processing layer.** Photo (camera or library on mobile via a single
   `accept="image/*"` chooser), text, and voice (Web Speech API). Images are
   compressed client-side to stay under the serverless request limit and either
   stored in object storage (S3/R2, env-gated) or inlined as base64.
2. **Multi-LLM classification.** Parallel inference across **OpenAI, Anthropic,
   and Google** models; a consensus engine selects the winning issue type +
   structured summary and surfaces per-model confidence/latency. Provider keys
   are env-gated; the exact model IDs are pinned in config.
3. **Jurisdiction routing engine.** GPS/address → point-in-polygon against a
   hand-verified boundary dataset (`@turf`) → responsible agency + intake
   channel. For locations outside the seeded set, a runtime
   `web_search_preview` lookup finds the city's official `.gov`/`.us` reporting
   page. Coverage today: **153 verified (jurisdiction × issue-type ×
   intake-channel) triples across 11 jurisdictions.**
4. **Agent submission layer.** Dispatches by the agency's intake method:
   **API** → Open311 GeoReport programmatic file; **email** → composed message
   with photo via Resend (env-gated); **web form / phone** → manual-assist with
   the report **pre-composed and copy-to-clipboard** at the official page.

## 4. Supporting services

- **Auth** — custom JWT session (httpOnly cookie) with email/password, guest
  reporting + later account claim, and env-gated **Google OAuth** sign-in.
- **Dashboard & community map** — Leaflet maps; the dashboard shows the user's
  own reports (numbered by filing order), the community map aggregates issue
  groups.
- **Status tracking** — a scheduled cron polls Open311 status where available;
  where it isn't, the app prompts the user after a window. **Web push + email**
  notify on updates.
- **Telemetry / ops** — PostHog (`report_classified` / `report_submitted`
  funnel + `time_to_submit_ms`), env-gated Sentry, `/api/health` DB probe and
  feature map, and structured alert logging.

## 5. Data model (key entities)

`User` (nullable password for guest/Google) · `Report` (issueType, description,
lat/lng, address, imageUrl, agencyId, status, submittedAt, customAgencyUrl) ·
`Agency` (jurisdiction, issueTypes[], intakeMethod, intakeUrl/Email/phone,
requiredFields, Open311 config) · `IssueGroup` (dedup cluster powering the
community map) · `PushSubscription`.

## 6. Tech stack

Next.js 16 (App Router) · React 19 · TypeScript (strict) · Tailwind CSS v4 ·
shadcn/ui · Prisma 7 · PostgreSQL (Neon) · Leaflet · Vercel · GitHub Actions CI.

## 7. Product assumptions that drive engineering design & cost

| Assumption / decision | Engineering consequence |
|---|---|
| **Platform = web-only, mobile-first PWA** (no native iOS/Android app) | One codebase, weekly iteration, no app-store review. Cost: we lose native push and native camera fidelity, so we proxy notifications via **web push + email**, and rely on the browser file/camera chooser. Tested on iOS Safari + Android Chrome. |
| **"One app works everywhere"** (jurisdiction-agnostic) | We cannot pre-integrate every city. Requires the routing engine + boundary data + a runtime web-search fallback, and a CI eval gate to keep routing accuracy honest as coverage grows. |
| **AI does the categorization** | Per-report inference cost and latency across three providers; mitigated by a small-model consensus and caching. Hard dependency on provider availability and pricing. |
| **Submit on the user's behalf** | Open311 and email can be automated; arbitrary city **web forms cannot** be reliably automated (different per city, CAPTCHAs, anti-bot, changing schemas), so web-form/phone are manual-assist by design — a deliberate scope and cost decision. |
| **Free to residents, bottom-up** | No per-city sales/integration work, but also no city-side data feed, which is why status tracking is best-effort (poll where APIs exist, prompt the user otherwise). |
| **Guest reporting** | Reports can exist with no user; the schema and auth must support anonymous rows and later account-claim. |

## 8. Key technical challenges & risks (for the PRD)

- **Routing correctness at boundaries.** A pothole's responsible agency flips
  across a street/jurisdiction line. Mitigation: real boundary polygons +
  point-in-polygon, contested-case handling that returns **both candidates and
  a clarifying question**, and a held-out CI eval (100%, 83/83) plus a
  boundary-data validation gate on every push.
- **Third-party intake fragility.** Many Open311 agencies don't expose a public
  `jurisdiction_id`, so they cannot truly auto-file and correctly **degrade to
  manual-assist** rather than failing. Agency links rot (e.g., a dead county
  URL), so links are audited and the build re-seeds agency data on deploy.
- **SSRF on user-supplied links.** The "paste the correct agency link" feature
  fetches a user URL server-side, so the check **blocks loopback/private/
  link-local/metadata addresses** before any fetch.
- **LLM cost, latency, and availability.** Three providers per classification;
  env-gated so the app still runs (degraded) without keys; consensus + caching
  bound cost.
- **Deploy/data drift.** Code ships to `main` but reference data only reaches
  prod when the DB is re-seeded; the build now runs the (idempotent) seed on
  deploy so fixes like a corrected agency link actually go live.
- **Image payload limits & offline.** Client-side compression keeps uploads
  under the serverless limit; an offline queue replays submissions and preserves
  the time-to-submit metric.

## 9. Security & quality gates

Open-redirect / gov-URL hardening on the official-form lookup, SSRF guards on
user links, atomic CONFIRMED→SUBMITTING→SUBMITTED state transitions to prevent
duplicate submissions, server-side validation of any user-selected agency, and a
coverage-ratchet test gate. CI runs lint+typecheck, tests+coverage, and the eval
suite (routing, boundary, readiness, end-to-end, submission) on every push.
