# Rescope + iOS app — implementation plan

Product: [DESIGN.md](DESIGN.md) · UI: [UIUX_DESIGN.md](UIUX_DESIGN.md).

## Phase 1: Move search into `search/`
Comes first: every later path (Makefile, Docker, helm, API work) assumes the new
layout. One task, because the move touches the files that every split would share.
Commit the pending `*/README.md` edits before starting.

- [ ] T1.1 `git mv` cmd, internal, etl, helm, terraform, ansible, databases, go.mod/sum, Makefile, DESIGN.md, IMPLEMENTATION_PLAN.md, .env.sample, .dockerignore → `search/`; `mv data search/data` (gitignored); fix Docker build contexts, helm/flyway paths, terraform/ansible relative paths, `.claude/skills/agent-conversation-test`, `.gitignore` → `/search/data/`; `go build ./... && go test ./...` from `search/` — see `search/` — depends: none
- [ ] T1.2 Root `README.md` (both modules, one line each + links) + root `Makefile` delegating (`make -C search …`, `make -C ios …`) — see `/` — depends: T1.1

## Phase 2: Contracts
API and app skeleton first, so server and app build in parallel against the same shapes.

- [ ] T2.1 HTTP API spec: `POST /devices`, `POST /searches` → job id, `GET /searches/{id}` (status + streamed options), `CRUD /watches`, `GET /status/{flight}/{date}`; JSON shapes for option/segment/ticket — see `search/api/openapi.yaml` — depends: T1.1
- [ ] T2.2 iOS skeleton: xcodegen `project.yml`, 4-tab `TabView`, ⚙ Settings, Makefile `device` target with `STORE=us|cn` → Info.plist, demo-mode store switch + `demo/` seed, Signing via gitignored xcconfig — see `ios/` — depends: T1.2

## Phase 3: Build (parallel)
Server endpoints, on-device data, and UI against a mock API client — all disjoint folders.

- [ ] T3.1 `search-api`: devices + searches over `dispatch.RunTask`/`routesearch`, async job table, reuse `catalog` cache — see `search/cmd/search-api` — depends: T2.1
- [ ] T3.2 Watches: table + migration, daily scheduler re-running searches, cap 10/device, APNs sender (token key from env) — see `search/internal/watches` — depends: T2.1
- [ ] T3.3 Status proxy: vendor client (pick vendor first, see DESIGN risks), 2-min cache, daily budget cap — see `search/internal/flightstatus` — depends: T2.1
- [ ] T3.4 Offline airport/airline DB: build script trimming OpenFlights → bundled SQLite (airports + tz, airlines, routes) + MCT table — see `ios/scripts/build-airports`, `ios/Resources` — depends: T2.2
- [ ] T3.5 API client + mock: typed client from T2.1, `MockFlightAPI` for previews/demo, offline result cache — see `ios/Sources/API` — depends: T2.1, T2.2
- [ ] T3.6 Trips store: SwiftData models (Trip, Segment), layover vs MCT check, Trips tab + Trip detail + Add trip (paste-to-fill, manual fallback) — see `UIUX_DESIGN.md → Trips` — depends: T2.2
- [ ] T3.7 Jet lag copy: bring `every-time/EveryTime/Features/Sleep/JetLag/*` (minus `NewTripSheet`, `JetLagTripsView`) + `JetLagPlannerTests`; adapter Trip segments → `Trip.Leg` via airport tz; profile in Settings — see `UIUX_DESIGN.md → Jet lag` — depends: T2.2
- [ ] T3.8 Explore tab: airport search, Airport/Airline detail — see `UIUX_DESIGN.md → Explore` — depends: T3.4

## Phase 4: Feature UI on real data
Needs the client (T3.5) and airport DB (T3.4) for pickers; trips (T3.6) for save-as-trip.

- [ ] T4.1 Search tab + Results + Option detail, all states, book deep link, Save as trip — see `UIUX_DESIGN.md → Search/Results/Option detail` — depends: T3.4, T3.5, T3.6
- [ ] T4.2 Watches tab + Watch sheet + detail sparkline, push registration + permission states — see `UIUX_DESIGN.md → Watch` — depends: T3.5
- [ ] T4.3 Flight status on segments + day-of Live Activity widget extension; status-driven trip updates re-plan jet lag — see `ios/Widget` — depends: T3.5, T3.6, T3.7
- [ ] T4.4 Backup: export/import zip, iCloud Drive daily, before-import snapshot (per `uiux` backup-restore pattern); trips + jet lag profile + watch mirror — see `ios/Sources/Backup` — depends: T3.6, T3.7

## Phase 5: Integrate + ship
Real server behind the app, then device walk-through.

- [ ] T5.1 Host `search-api` + scheduler (single box, not the k8s fleet) with TLS; app base URL per build config — see `search/terraform` — depends: T3.1, T3.2, T3.3
- [ ] T5.2 End-to-end on device: S1–S6 from UIUX stories, real search + push + status — depends: T4.*, T5.1
- [ ] T5.3 `STORE=cn` gating: hide Search/Watches tabs if Google Flights unreachable — see `ios/Sources/App` — depends: T4.1, T4.2
- [ ] T5.4 App Store prep: privacy labels (device id, push token), prices disclaimer, screenshots in demo mode — depends: T5.2
