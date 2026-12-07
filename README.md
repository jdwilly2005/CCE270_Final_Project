# Fieldwork — Construction Scheduling Game

Fieldwork is a browser-based construction scheduling game for practicing CPM logic, critical-path decisions, activity crashing, and cost/schedule tradeoffs. The app is a standalone HTML file with no build step or external runtime dependencies.

## Run the game

Open [index.html](./index.html) in a browser, or serve this folder with any static web server. Choose a construction sector, then use the Planning screen to adjust activity durations, relationships, and the workweek before starting an attempt. You can also change durations, relationships, lags, planned starts, and the workweek while the clock runs; each edit costs a $250 change fee and applies at the next workday. Weakening a hard relationship so its successor starts earlier than the original rule allows causes a subcontractor conflict: the successor is delayed by the working days it started early plus 2, and can no longer be crashed. A normal workday advances every 4 seconds; weekly reviews remain paused until you choose **Continue to next week**. Each of the three projects has two attempts, and the final total uses the better attempt for each project.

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
