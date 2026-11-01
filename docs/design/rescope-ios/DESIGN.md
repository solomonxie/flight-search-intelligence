# Rescope: search engine + iOS flight app

## Problem

Repo is one product today: a Go cheap-fare engine plus a planned email agent.
The engine is real but only reachable from a terminal; `cmd/search-api` is a
stub. Nobody can use it day to day. A phone app is where people actually plan
and take flights, and it gives the engine a real client.

## Goals

- Repo = two sibling modules: `search/` (engine, agent, infra) and `ios/` (app).
- iOS v1 features:
  - **Cheap-fare search** — engine's split tickets, flexible dates, RT vs 2×OW.
  - **Price watch** — watch route + date range, push on drop below target.
  - **My trips + flight status** — saved itineraries, live status, Live Activity.
  - **Airport & airline info** — offline: airports, airlines, routes, min-connect.
  - **Jet lag planner** — copied from every-time; legs come from My trips, not typed.
- App useful offline / without server: trips, airport info, last results.
- Email agent kept as-is, a second client of the same engine.

## Non-goals

- Booking or payment in-app — deep-link out to airline / Google Flights.
- Accounts, login, social. Device-scoped anonymous identity only.
- Android, web, iPad-specific layout (runs on iPad, not optimised).
- In-app chat with the LLM agent (possible later; email stays the channel).
- Rewriting engine algorithms — move + expose, not redesign.

## Options considered

| Area | Option | Deciding factor |
|---|---|---|
| Layout | **`search/` + `ios/` at root** | clean siblings; root = README + shared docs |
| | Go stays at root, add `ios/` | root stays search-centric; no real separation |
| | `backend/` + `infra/` + `ios/` | splits engine from its own helm/terraform for no gain |
| Data path | on-device only | can't scrape on device; App Review + fragility |
| | server only | trips/airport info dead offline |
| | **hybrid** | offline features on device, search/watch/status via server |
| Go module path | **keep `flight-search-intelligence`** | zero import churn; `go.mod` just moves into `search/` |
| | rename to `…/search` | touches every import for nothing |
| App stack | **native SwiftUI + xcodegen** | matches other apps; jet lag Swift copies as-is; Live Activity native |
| | React Native | rejected: bundler/dev-server toolchain, Live Activity still needs Swift |
| Jet lag | **copy every-time's `JetLag/` + tests** | proven model, offline; adapt `WorldCity` → airport tz |
| | shared Swift package across repos | cleaner, but cross-repo dependency for one feature; revisit if both keep changing |
| Flight status | **server proxy to a status vendor** | key stays server-side; caching cuts vendor cost |
| | user-supplied API key | bad UX for a mainstream feature |

## Decision

- **Move** all Go + infra into `search/` with `git mv` (history kept). Root
  keeps `README.md`, `docs/`, `.claude/`, thin `Makefile` delegating to
  `search/` and `ios/`.
- **Hybrid client.** On device: trips, airport/airline DB, cached results,
  watch list mirror. Server: search, watch evaluation + APNs push, status proxy.
- **`search-api` becomes real**: HTTP/JSON over existing `routesearch` +
  `dispatch`. Long searches are async (job id + poll), same as the agent loop's
  `search-tasks` path, so one execution path serves app and email.
- **Jet lag** = every-time's planner (PRC model, see its `docs/design/jet-lag/DESIGN.md`),
  fed by a saved trip's segments (airport tz + times). Solves every-time's
  open "flight-number lookup" item. Local notifications, on device.
- **Identity**: per-install random device id + APNs token. No PII stored server-side.
- **Demo mode + `STORE=us|cn`** per iOS convention — trips are personal data.

## Data & integrations

| Data | Where | Notes |
|---|---|---|
| Trips, segments, notes | device (SwiftData) | user-authored → backup/export |
| Jet lag profile + per-trip settings | device | age, chronotype, usual bed/wake, melatonin; backed up |
| Airports, airlines, routes | device, bundled from OpenFlights | ~1–2 MB trimmed; refreshed per app release |
| Min-connect times | device, bundled table | curated per major hub; default 60/90 min dom/intl |
| Search results | server cache (`catalog`), device last-N | price cache already exists |
| Watches | server (`watches` table) + device mirror | server evaluates; device shows |
| Flight status | server proxy → vendor | cache ~2 min per flight; push on change for trips |
| Push | APNs (token auth key) | server-side only |

Server calls: `POST /searches`, `GET /searches/{id}`, `CRUD /watches`,
`GET /status/{carrier}{number}/{date}`, `POST /devices`.

## Risks / open questions

- **Scraping Google Flights** at app scale — rate limits, ToS, IP blocks.
  Existing `ratelimit` + cache help; may need a licensed fare API later.
- **App Review** — showing scraped fares; mitigate with "prices from public
  sources, may change" + deep-link to book. Not a scraping app on device.
- **Status vendor + cost** — pick between AeroDataBox / FlightAware AeroAPI /
  aviationstack after price check; budget caps per day.
- **Hosting** — `search-api` + watch scheduler need an always-on box;
  existing helm/terraform target is a k8s fleet, likely oversized for v1.
- **Watch cadence vs scrape budget** — N watches × daily re-search; cap
  watches per device (e.g. 10) until measured.
- **Jet lag fork drift** — fixes in every-time won't flow here; port its
  `JetLagPlannerTests` too so both copies stay checkable.
- **China store** — Google Flights unreachable from CN; `STORE=cn` may hide
  search/watch and keep trips + airport info only.
