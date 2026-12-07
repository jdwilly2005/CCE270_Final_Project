# Fieldwork — Construction Scheduling Game

Fieldwork is a browser-based construction scheduling game for practicing CPM logic, critical-path decisions, activity crashing, and cost/schedule tradeoffs. The app is a standalone HTML file with no build step or external runtime dependencies.

## Who it is for

Construction management and civil engineering students (for example, CCE 270 classmates), and early-career project engineers and assistant superintendents. It runs in a laptop or desktop browser with no install or account.

## Screenshots

**Planning:** review the project, the CPM schedule and the critical path, then adjust the plan.

![Planning screen showing project facts and a Gantt chart with critical activities in red](./screenshots/planning.webp)

**Running:** watch the schedule advance one working day at a time and make changes as you go.

![Running screen showing the live Gantt chart, run controls and the editable activity table](./screenshots/running.webp)

## Run the game

**Play online:** https://jdwilly2005.github.io/CCE270_Final_Project/

Open [index.html](./index.html) in a browser, or serve this folder with any static web server, for example `python3 -m http.server 8765` and then open `http://localhost:8765/index.html`. Choose a construction sector, then use the Planning screen to adjust activity durations, relationships, and the workweek before starting an attempt. You can also change durations, relationships, lags, planned starts, and the workweek while the clock runs; each edit costs a $250 change fee and applies at the next workday. Weakening a hard relationship so its successor starts earlier than the original rule allows causes a subcontractor conflict: the successor is delayed by the working days it started early plus 2, and can no longer be crashed. A normal workday advances every 4 seconds; weekly reviews remain paused until you choose **Continue to next week**. Each of the three projects has two attempts, and the final total uses the better attempt for each project.

## Weather-event model

Each project is assigned one of four illustrative U.S. reference locations: Phoenix, Atlanta, Seattle, or Minneapolis. This uniformly sampled four-location frame is **not nationally representative** and does not weight locations by construction-project frequency.

Historical NOAA GHCN-Daily observations from 2016 through 2025 inform a monthly weather-condition proxy. A date qualifies when precipitation is at least 0.10 inches or snowfall is at least 1.0 inch. If a qualifying day occurs while critical outdoor work is in progress, that activity receives a one-working-day delay. NOAA observations are weather conditions, not recorded construction stoppages; the thresholds and one-day effect are explicit educational assumptions, not universal construction rules. Daily draws are independent and do not recreate storm sequences or weather clustering.

Material delays, rework, regional hazards, and catastrophic site-loss events are disabled because supported project-level occurrence and consequence rates are not established. The other 15 project concepts use deterministic generated activity data and provisional estimates; they are not independently researched project estimates.

## Developer validation

Use [qa.html](./qa.html) for the separate fast-mode QA harness. It embeds the game with a deterministic seed and provides controls for starting a test attempt, injecting a controlled weather event, and validating the scenario library. The test API is enabled only in the fast-mode game embedded by that page.

## Data sources and methodology

- [NOAA Global Historical Climatology Network Daily](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) — historical precipitation and snowfall observations. Station IDs, monthly counts, and filtering rules are documented in [spec.md](./spec.md).
- [NOAA Access Data Service API documentation](https://www.ncei.noaa.gov/support/access-data-service-api-user-documentation) — NOAA data access reference.
- [U.S. Army Corps of Engineers ER 415-1-15](https://www.publications.usace.army.mil/Portals/76/Publications/EngineerRegulations/ER_415-1-15.pdf) — construction weather-delay guidance. The game proxy does not claim to satisfy the regulation's adverse-weather delay-day criteria.
- [U.S. Government Accountability Office Schedule Assessment Guide](https://www.gao.gov/assets/gao-12-120g.pdf) — CPM schedule concepts.

## Contributing

Keep gameplay behavior, source limitations, and validation expectations synchronized in [spec.md](./spec.md). Run the relevant cases in the spec and use `qa.html` for browser validation before proposing changes.

## Team contributions

### JD Wilson: schedule engine

- Set up the shared repository and team rules, and wrote the schedule-engine parts of the spec (CPM, cost rules, subcontractor conflicts, clock).
- Ran the design review and recorded the team's decisions.
- Directed AI-agent work on the engine, building on the first working version Andrew Rice built: fixed total-float and crash-limit errors, added relationship, lag, planned-start and work-week edits during a run, added subcontractor conflicts, and stopped delay days from earning refunds.
- Validated the engine. Results are in [validation.md](./validation.md); agent chats are in [chats/jd-wilson/](./chats/jd-wilson/).

### Andrew Rice: events, scoring and scenario data

*Drafted from the commit history and prompt log; Andrew to confirm.*

- Wrote the spec's random events, scoring, scenarios and outputs sections, and the validation plan.
- Defined the scenario library: four sectors, 16 project concepts and 48 activity sets.
- Built the first working app in stages: page layout, fixtures, CPM, costs and scoring, run clock and game flow.
- Built the NOAA weather-event model, the separate `qa.html` test page and this README.

### Harrison Coy: screens and How to Play

*Drafted from the commit history and prompt log; Harrison to confirm.*

- Wrote the spec's users, screens and out-of-scope sections.
- Drafted the How to Play instructions.
