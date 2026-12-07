# Validation results: schedule engine (JD Wilson), 2026-12-07

Expected values were worked by hand from `spec.md` before comparing. Days are working days unless marked weekdays; money is US dollars.

**How they were run:** engine functions in JavaScriptCore; screen and clock checks in a temporary single-file copy of `qa.html` + `index.html` in the app's file preview (browser storage replaced with memory). The real `qa.html` over a local web server was **not** run (see the last section).

## Validation cases

| Check | Expected | Actual | Result |
|---|---|---|---|
| 1. CPM, mixed relationships (ES/EF/LS/LF) | A 0/4/0/4, B 5/8/5/8, C 2/7/2/7, D 7/9/7/9, E 0/2/7/9; finish day 9; E float 7 days; A–D critical | Same | Pass |
| 2. Cost and score | $22,600; schedule 30, budget 0, score 30 points | Same | Pass |
| 3. Seed 270, residential: replay of the whole game | Same 3 projects, locations, weather and results | Identical (6 attempts, twice) | Pass |
| 3. Project 1, SFH-03, Minneapolis, both attempts | 9 delay days, finish day 44, $60,000 + $44,000 + $4,000 = $108,000, 10 + 10 = 20 points | Same on both | Pass |
| 3. Project 2, APT-02, Phoenix, both attempts | 1 delay day, finish day 36, $96,000 + $57,600 = $153,600, 50 + 70 = 120 points | Same on both | Pass |
| 3. Project 3, APT-03, Seattle, both attempts | 7 delay days, finish day 42, $96,000 + $67,200 + $3,200 = $166,400, 30 + 30 = 60 points | Same on both | Pass |
| 3. Weather effect | 1 day added per hit; $0 event cost; no hit once only indoor work remains | Days added = hits; $0; later weather days had no effect | Pass |
| 4. Subcontractor conflict, seed 305 | 3 days early, 5 days delay, C02 9 days, not crashable, finish day 37, $97,250, 114 points | Same | Pass |

## Property checks and edge cases

| Check | Expected | Actual | Result |
|---|---|---|---|
| CPM equations, 5,000 random FS/SS/FF networks with lags and planned starts | 0 differences from an independent calculation; no LF past finish | 0 differences | Pass |
| LF capped at finish: A (10) to B (2), SS lag 0 | Finish 10; A LF 10, float 0; B LF 10, float 8 days | Same | Pass |
| Two tied paths, terminal activity, planned start later than logic | Finish 7; both paths float 0; terminal float 4; delayed activity starts day 3, float 2 days | Same | Pass |
| Loop refused (Planning and during a run) | Message; nothing changes | Same; fees stay $0 | Pass |
| Planning fees: change one item, then change it back | $250, then $0 | Same | Pass |
| Planning fees: remove a link and add it back | $250, then $0 | Same | Pass |
| Planning fees: 2 durations and work week, then Start | $750 charged once; total $95,250 | Same | Pass |
| Reset | Baseline plan, $0 fees, $95,000 | Same | Pass |
| Crash C01 by 1 day | $2,000 crash + $250; total $96,250 | Same | Pass |
| Lengthen C01 by 2 days | $2,000 refund; total $95,250 | Same | Pass |
| Delay days earn no refund (X01 lengthened 2 days, conflict 5 days, weather 1 day) | Refund $500 (X01 only); total $98,000 on Planning, Running and Results | Same (**fixed today**) | Pass |
| Same run after crashing C08 by 1 day, to the finish | Total $99,250 on all three screens; finish day 37 | Same | Pass |
| Liquidated damages at day 40 and day 41 | $0 and $1,000 | Same | Pass |
| 6-day week, 35 days | Finish Apr 9; 30 weekdays; 5 Saturdays = $2,500; $92,750 | Same | Pass |
| 7-day week, 35 days (also played through) | Finish Sun Apr 4; 25 weekdays; 10 weekend days = $5,000; $90,250 | Same | Pass |
| Saturday finish (day 48, 6-day week) | Scores as Fri Apr 23: $0 damages, 50 schedule points; $104,000 | Same | Pass |
| Sunday finish (day 56, 7-day week) | Scores as Fri Apr 23: $0 damages, 50 schedule points; $108,000 | Same | Pass |
| Crash balance, every critical activity in all 48 sets | Net 0.5% to 1.5% of budget; 1 day crashed saves 1 day | 384 activities, all 1.000% | Pass |
| Scenario library | 48 sets validated | 48 | Pass |
| Injected weather event | Run pauses; one critical outdoor activity +1 day; $0; no effect when only indoor work; other types refused | Same | Pass |
| Monthly weather probabilities against the spec table | 48 of 48 | 48 of 48 | Pass |
| `qa.html` weather-model checks | Pass | Pass | Pass |
| `qa.html` run-time edit checks | 22 of 22 | 22 of 22 | Pass |
| `qa.html` subcontractor conflict checks | 35 of 35 | 35 of 35 | Pass |

## Simulation clock, normal speed (seed 6, SFH-01)

| Check | Expected | Actual | Result |
|---|---|---|---|
| Time per workday | 4 seconds | 4.00 to 4.02 seconds | Pass |
| Edit made during day 1 | Not charged until the next tick | $0 until day 2, then $250 | Pass |
| Weather event | Clock stops until Continue | Still paused after 9 seconds; next day 4 seconds after Continue | Pass |
| End of week 1 | Pauses until **Continue to next week** | Still paused after 12 seconds | Pass |
| Unworked weekend | Skipped | Fri Mar 5 to Mon Mar 8 in one 4-second tick | Pass |

## Open items (not changed)

- **FF link with a started successor:** if the predecessor is then lengthened, it can show negative float (example: −3 days) and is not marked critical, so weather cannot hit it. The spec does not say how this should work.
- **Spec contradiction:** the game has a manual Pause button; the spec says there are no other pauses.
- **Team decision pending:** 6- and 7-day weeks are cheaper than 5-day weeks ($92,750 and $90,250 against $95,000, including the $250 change fee).
- **Screens (spec Outputs):** no cost to date or $/% over or under on Running; no relationship arrows or weekend shading on the Gantt chart. The Results tab, opened during a run, still says "Planning estimate only."
- **Event log:** shows each event's date, not its week.

## Still to check by hand

In the project folder run `python3 -m http.server 8765`, open `http://localhost:8765/qa.html`, and click:

1. **Validate scenario library** — `"validated": true`, 48 activity sets.
2. **Run weather-model checks** — "checks passed".
3. **Run run-time edit checks** — "Run-time edit checks passed."
4. **Run subcontractor conflict checks** — "Subcontractor conflict checks passed."

Then open `http://localhost:8765/index.html`, start an attempt, and look over the Planning, Running and Results screens (layout was not checked visually).
