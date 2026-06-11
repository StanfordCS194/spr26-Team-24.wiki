# Sarah Hashash: Nexa Contributions

Note: Ideally for a final wiki this page would be deleted. This page is only kept since it was mentioned during SGM to just post it to wiki.

_Stanford CS 194, Spring 2026 (Team 24)_

This page summarizes my individual contributions to the Nexa civic-reporting project, drawn from the GitHub repository (`StanfordCS194/spr26-Team-24`) and the project Wiki. The two-stage classification work (PR #73, still in flight) is intentionally excluded.

## Code Contributions (Pull Requests)

### PR #64: Draggable map pin for location correction

**Branch:** `feat/map-pin-drop-location` &nbsp; **Closes:** #28

- New `LocationMap` client component built on Leaflet + `react-leaflet` with OpenStreetMap tiles. Chose OSM over Mapbox or Google because the app already uses Nominatim for reverse geocoding, so no new API-key plumbing or Vercel environment variables were required.
- After GPS detect or address autocomplete, a small map appears under the Location card with a draggable pin on the captured coordinates. Dragging the pin updates the wizard's latitude/longitude state, so the report is filed at the corrected location.
- Dynamic-imported with `ssr: false` because Leaflet touches `window` at module load.
- Added a type shim `src/types/static-images.d.ts` for `*.png` imports, because CI runs `tsc --noEmit` without ever building Next and `next-env.d.ts` is gitignored.

### PR #63: Voice input via Web Speech API

**Branch:** `feat/voice-input-web-speech-api` &nbsp; **Closes:** #40

- New `useSpeechRecognition` hook in `src/hooks/`, mirroring the style of the existing `useGeolocation` and `useImageUpload` hooks.
- Microphone button on the Describe step uses the browser's native `SpeechRecognition` (webkit-prefixed on Safari).
- Single-utterance mode (`continuous: false`), so each tap captures one phrase and appends to the existing description with proper spacing.
- Unsupported browsers (Firefox) hide the button entirely rather than render a dead control. Permission-denied surfaces an inline error message.

### PR #66: Relative timestamps on the dashboard

**Branch:** `feat/relative-timestamps` &nbsp; **Closes:** #65

- New `formatRelativeTime()` and `formatFullDateTime()` helpers in `src/lib/utils.ts` using native `Intl.RelativeTimeFormat`, with no new dependencies and no bundle growth.
- Replaced full-datetime strings with friendlier relative forms ("5 minutes ago") across the dashboard rows, the "Most Recent" stat card, and the Confirmed/Submitted step in the report flow.
- Falls back to a short absolute date ("May 13", or "May 13, 2025" across years) for anything older than a week.
- Each value is wrapped in a `<time>` element with `title` set to the full datetime, so hovering still shows the exact moment and screen readers get a machine-readable `dateTime`.

### PR #72: "Is it fixed?" prompt for stale reports

**Branch:** `feat/is-it-fixed-prompt` &nbsp; **Closes:** #39

- New `POST /api/reports/[id]/resolution` route that sets `userResolved` / `userResolvedAt` and flips the report's status to `RESOLVED` when the user confirms.
- Prisma schema additions on the Report model (`userResolved Boolean?`, `userResolvedAt DateTime?`).
- Dashboard UI: after 14 days without API tracking, a prompt asks the user whether the issue was fixed. A "Yes" answer resolves the report.

### PR #74: Agency seed data (Palo Alto and neighbors)

**Branch:** `feat/agency-seed-data`

- New `prisma/seed.ts` script seeding Palo Alto 311, California BAR (vehicle emissions), Menlo Park ACT, Mountain View Public Works, and Santa Clara County Public Works.
- Prisma migration adding a `requiredFields` JSON column and a unique `(jurisdiction, name)` constraint on the Agency model.
- Wired `npm run db:seed` for repeatable local and preview database setup.

### PR #6: Initial test PR (`sarah-test`)

Early-scaffolding PR.

## Wiki Contributions

Wiki commits authored under `shashash@stanford.edu`, concentrated around the project's measurement and user-testing documentation:

- **Measure For Success** (`Measure-For-Success.md`): created and iterated. Defines the OKRs and KPIs used to measure Nexa's progress through spring quarter, including a 0 to 3 score key.
- **Midpoint User Testing Plan** (`Midpoint-User-Testing-Plan.md`): primary author with multiple iterative edits. Defines purpose, primary research question, methodology, recruitment, and the scoring rubric for the midpoint user-testing study.
- **Midpoint User Testing Write-up** (`Midpoint-User-Testing-Write-up.md`): created and iterated. Documents an in-person session with three testers (Zoom audio-recorded) plus two post-session survey responses.
- **Customer Discovery Summary** (`Customer-Discovery-Summary.md`): contributed sections including target-audience / "desperate user" framing.
- **Home page and Sidebar**: multiple edits to the wiki's index and navigation.
- **Fictitious page, Sarah**: team-intro / bio page.
