# Flight app — UI/UX

Product: [DESIGN.md](DESIGN.md) · Build: [IMPLEMENT_PLAN.md](IMPLEMENT_PLAN.md).
Native SwiftUI, iOS 26+. Mocks 60 cols, glyphs per `uiux` notation.

## Stories

| # | Story | Scenario → result | Edge / failure |
|---|---|---|---|
| S1 | As a traveller I want the cheapest way to fly A→B so I don't overpay | enter YVR→PEK, Dec 15 ±3d → ranked options incl. split tickets → tap → book out | server down → offline banner, last results; no fares → "No flights found" |
| S2 | As a planner I want to be told when a fare drops so I don't check daily | from result tap 🔔 → set target $800 → push "YVR→PEK now $742" | push denied → watch still listed, badge only; cap 10 reached |
| S3 | As a flyer I want my trips and live status in one place | add trip (paste confirmation / flight no.) → card shows gate, delay, countdown, Live Activity on day | unknown flight no. → manual entry; offline → last status + age |
| S4 | As a flyer with a connection I want to know if my layover is tight | trip with 2 segments → "Layover 55 min · min 70 at YYZ ⚠" | airport without MCT → default 60/90 |
| S5 | As a curious traveller I want airport/airline facts offline | Explore → search "Narita" → tz, terminals, airlines, routes | no match → "No airport matches" |
| S6 | As a long-haul flyer I want to beat jet lag | trip detail → Jet lag → plan from trip legs, notifications | first time → profile sheet; same tz → "No jet lag expected" |

## Screen map

```
Launch ──▶ TabView
  ├ Search ── [[Search]] ──▶ Results ── tap ──▶ Option detail ──▶ [Safari: book]
  │                              └ 🔔 ──▶ Watch sheet
  ├ Watches ─ tap ──▶ Watch detail (price history) ── Search again ──▶ Results
  ├ Trips ── + ──▶ Add trip (sheet) ── paste / flight no. / manual
  │         └ tap ──▶ Trip detail ─┬ segment ──▶ Flight status
  │                                └ Jet lag ──▶ Jet lag plan ──(first)──▶ Profile sheet
  └ Explore ─ search ──▶ Airport detail ── airline ──▶ Airline detail
  ⚙ (every tab, top-right) ──▶ Settings
  [Live Activity / Dynamic Island] ◀── Trips (day of flight)
```

Pages = things you navigate within (results, trip, airport). Sheets = create/edit
(add trip, watch, profile). Every pushed page traces to S1–S6.

## Search (tab 1) — S1

```
Search                                         ⚙
╭──────────────────────────────────────────────╮
│ From                     Vancouver (YVR)   › │
│ To                         Beijing (PEK)   › │
├──────────────────────────────────────────────┤
│ [ One way | ROUND TRIP ]                     │
│ Depart                   Tue, Dec 15     ›   │
│ Return                   Sun, Jan 10     ›   │
│ Flexible dates                 ±3 days   ›   │  ← unfolds in place
├──────────────────────────────────────────────┤
│ Split tickets                           ─●   │  ← engine's two-ticket search
│ Passengers                   1 adult     ›   │
╰──────────────────────────────────────────────╯
                [[ Search ]]

RECENT
YVR → PEK · Dec 15 – Jan 10                 $812 ›
SFO → JFK · Dec 5                           $219 ›
```

Airport rows unfold in place with an autofocused search box (offline DB).

## Results — S1

```
‹ Search    YVR → PEK · Dec 15–Jan 10          🔔
Cheapest $742 · 38 options          [ Sort: Price ▾]
─────────────────────────────────────────────────
╭──────────────────────────────────────────────╮
│ $742                    SPLIT · via ICN      │  ← tag says why it's cheap
│ 11:40 AM → 6:05 PM+1      23h 25m · 1 stop   │
│ Air Canada + Korean Air  · 2 tickets ⓘ       │  ← ⓘ: separate tickets risk
╰──────────────────────────────────────────────╯
╭──────────────────────────────────────────────╮
│ $798               DATE · Dec 13 saves $46   │
│ 1:15 PM → 4:30 PM+1       13h 15m · nonstop  │
│ Air China                                    │
╰──────────────────────────────────────────────╯
╭──────────────────────────────────────────────╮
│ $812                         Plain search    │
│ 1:15 PM → 4:30 PM+1       13h 15m · nonstop  │
╰──────────────────────────────────────────────╯
```

States:
```
loading   ⟳ Searching 3 ways to save…  (cheapest-so-far cards stream in)
partial   ⚠ Split-ticket search timed out — showing the rest
empty     No flights found for these dates   [ Try ±3 days ]
offline   ⚠ Offline — showing results from 2 h ago
error     ⚠ Search failed  ( Try again )
```

## Option detail — S1, S4

```
‹ Results              $742
YVR ──✈── ICN ──✈── PEK                 2 tickets
─────────────────────────────────────────────────
Ticket 1 · Air Canada AC 63              $388
  Tue Dec 15  11:40 AM YVR → 3:55 PM+1 ICN
LAYOVER ICN · 2h 10m                       ✓ ok   ← vs min-connect
Ticket 2 · Korean Air KE 853             $354
  Wed Dec 16  6:05 PM ICN → 7:00 PM PEK
─────────────────────────────────────────────────
⚠ Separate tickets: a delay on ticket 1 won't
  rebook ticket 2. Leave time to re-check bags.
[[ Book on Google Flights ]]   ( Save as trip )
```

## Watch sheet + Watches tab — S2

```
▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
Watch YVR → PEK                       ( Cancel )
Dates           Dec 12–18 · return Jan 7–13  ›
Notify below                          $ 800
Include split tickets                     ─●
Now $742 — you'll hear when it drops lower.
                [[ Watch ]]
```

```
Watches                                        ⚙
YVR → PEK  Dec 12–18          $742 ↓ $70     ›   ← vs when added
SFO → JFK  Dec 5               $219 —        ›
LHR → NRT  Mar 1–7            $1,104 ↑ $38   ›
Checked 3 h ago · daily
```

Watch detail: price sparkline (per check), target line, ( Search again ), ( Stop watching )!.

```
empty     No watches yet. Tap 🔔 on any search.
denied    ⚠ Notifications off — prices still update here  ( Settings )
cap       10 of 10 watches · stop one to add another       ← Watch button disabled
```

## Trips (tab 3) — S3

```
Trips                                      +   ⚙
UPCOMING
╭──────────────────────────────────────────────╮
│ Beijing                          in 47 days  │
│ Dec 15 · YVR → ICN → PEK · 2 flights         │
╰──────────────────────────────────────────────╯
TODAY
╭──────────────────────────────────────────────╮
│ AC 63  YVR → ICN        ● On time            │
│ Gate D52 · boards 11:00 AM · in 2h 14m       │
╰──────────────────────────────────────────────╯
PAST                                       (4) ›
```

Add trip sheet (paste-to-fill pattern: header bracket toggles paste mode):
```
▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
Add flight (paste confirmation)       ( Cancel )
╭──────────────────────────────────────────────╮
│ Flight number            AC 63               │
│ Date                     Tue, Dec 15     ›   │
╰──────────────────────────────────────────────╯
  → AC 63 · YVR 11:40 AM → ICN 3:55 PM+1  ✓     ← status lookup fills route/times
( Add another flight )          [[ Save trip ]]
```
Lookup failed or offline → From/To/Depart/Arrive fields appear for manual entry.

## Trip detail + Flight status — S3, S4, S6

```
‹ Trips             Beijing                  ⋯
Dec 15 – Jan 10 · 4 flights
─────────────────────────────────────────────────
AC 63  YVR → ICN   Dec 15 11:40 AM  ● On time  ›
LAYOVER ICN 2h 10m · min 70                ✓
KE 853 ICN → PEK   Dec 16 6:05 PM   ● Sched.   ›
…
─────────────────────────────────────────────────
Jet lag  · YVR → PEK, 16h ahead            ›
```

```
‹ Beijing           AC 63
YVR  11:40 AM  ─────✈────  ICN  3:55 PM+1
Terminal M · Gate D52      Terminal 2 · Gate —
● Delayed 25 min — departs 12:05 PM
Boards 11:25 AM · Baggage —
Updated 2 min ago
```
```
offline   Last status 1 h ago · ⚠ offline
unknown   No live status for this flight yet (opens ~48 h before)
```

## Jet lag — S6

Copied from every-time: **plan timeline** per `every-time/docs/design/jet-lag/UIUX_DESIGN.md`
(day columns light · caffeine · sleep · melatonin, now-line, popovers, 🔔),
**profile sheet** per `every-time/docs/design/iphone-v1/uiux/sleep.md`.
Only change: no new-trip sheet — the trip's segments are the legs.

```
‹ Beijing      Jet lag · YVR → PEK          🔔
☀ bright  ☀ some  ⊘ light  ☕ ok  ⊘☕  🌙  💊
(every-time day timeline, unchanged)
```
```
first     → Profile sheet, then plan
same tz   No jet lag expected on this trip
edited    Trip flights changed — plan updated   ← toast
```

## Explore (tab 4) — S5

```
Explore                                        ⚙
┌──────────────────────────────────────────────┐
│ 🔍 Airport, city or airline                  │
└──────────────────────────────────────────────┘
NEARBY / RECENT
Vancouver Intl (YVR)            Vancouver   ›
Incheon Intl (ICN)                  Seoul   ›
```
```
‹ Explore       Incheon (ICN)
Seoul, South Korea · 2:41 AM local (UTC+9)
Min connection  70 min intl · 45 dom
AIRLINES (68)                             ›
ROUTES   YVR · PEK · NRT · LAX · … (180)  ›
```

## Settings

```
‹ Back        Settings
Home airport                   YVR        ›
Currency                       CAD        ›
Notifications                             ›
Jet lag profile                           ›
BACKUP ⓘ
Export backup…   ·   Import backup…
iCloud Drive                              ─●
DEMO
Demo mode                                 ○─
Reset demo data
About · Prices from public sources ⓘ
```

## Components & copy

| Key | String |
|---|---|
| `search.cta` | Search |
| `results.loading` | Searching 3 ways to save… |
| `results.tag.split` | SPLIT · via %@ |
| `results.tag.date` | DATE · %@ saves %@ |
| `option.split.warning` | Separate tickets: a delay on ticket 1 won't rebook ticket 2. Leave time to re-check bags. |
| `option.book` | Book on Google Flights |
| `watch.push.title` | %@ → %@ now %@ |
| `watch.push.body` | Down %@ since you started watching. |
| `trip.layover.tight` | Layover %@ · min %@ at %@ |
| `status.updated` | Updated %@ ago |
| `jetlag.none` | No jet lag expected on this trip |
| `about.prices` | Prices come from public sources and can change before you book. |

New components: **fare card** (price · tag · times · carriers), **route strip**
(`YVR ──✈── ICN ──✈── PEK`), **status dot** (● green on time / amber delayed / red cancelled).

## Deviations from the `uiux` skill

None. Jet lag timeline reuses every-time's documented deviations-free design.
