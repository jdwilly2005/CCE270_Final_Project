# Spec: Construction Schedule Game (working title)

## Purpose

A browser game that teaches construction scheduling. At the start of a game, the player selects a construction sector. The game draws three distinct project/activity-set combinations from that sector's library. For each project, the player manages a CPM schedule of 12 to 15 activities on an 8-week (40-working-day) project, reacts to random problems like weather and late materials, and tries to finish on or before the contract date and under the contract budget.

- The player learns how relationships (FS, SS, FF), lags, the critical path, and crashing affect the finish date and the cost.
- The player plays 3 randomly drawn projects, gets 2 attempts at each, and the final score is the sum of the best attempt for each project.

## Users

- **Who:** Construction management and civil engineering students (for example, CCE 270 classmates), plus early-career project engineers and assistant superintendents.
- **What they already know:** The basic order of construction work (sitework, foundations, framing, finishes), how to read a Gantt chart, and what a budget and a deadline are.
- **What they may not know yet:** Start-to-Start and Finish-to-Finish relationships, lags, total float, and the cost of crashing. The game's instructions screen explains these terms in one or two sentences each.
- **Where they play:** On a laptop or desktop browser. No install, no account.

## Inputs

**Scenario library and game setup (built into the game):**
- The player selects one sector: residential, commercial, industrial, or heavy civil.
- Each sector contains 4 project concepts. Each concept has a larger candidate activity catalog and exactly 3 distinct, validated activity-set variants. A variant is a constrained random subset of its concept's catalog, with 12 to 15 activities. The game randomly selects among the 3 variants using the game seed.
- At the start of a game, uniformly draw 3 distinct concept-and-activity-set combinations without replacement from the selected sector's 12 combinations. A concept may appear more than once if a different activity-set variant is drawn; the exact same combination cannot repeat in that game. Combinations may repeat in later games.
- Scenario selection is seeded and repeatable: the same sector and game seed produce the same 3 ordered combinations. Both attempts for a project reuse its selected concept, activity set, location, and event stream, subject to the existing attempt-2 catastrophic-event rule.
- Derive separate deterministic random streams for project/set selection, project location, and event generation from the game seed so event draws cannot change which projects were selected.
- The full library contains 4 sectors × 4 concepts per sector × 3 activity sets per concept = 48 concept-and-activity-set combinations.
- The first project concept's complete data, including all 3 activity sets, will be fully defined before any code is written.
- Each selected project has:
  - Project name and description
  - U.S. project location (city/county and state), selected randomly once per scenario from locations with weather and hazard data, then reused for both attempts. The scenario seed fixes the selected location.
  - Contract start date (calendar date, a Monday). The project start is fixed; the player cannot move it.
  - Contract duration: 40 weekdays (8 weeks, Monday to Friday). The contract date is the 40th weekday.
  - Contract budget ($)
  - General conditions cost ($ per weekday): site overhead that accrues every weekday the project is open
  - Overtime premium ($ per weekend day worked), used when the player picks a 6- or 7-day work week
  - Liquidated damages ($ per weekday late)
  - 12 to 15 activities, each with:
    - ID and name
    - Normal duration (working days) and minimum (crash) duration (working days)
    - Base cost ($)
    - Crash cost ($ per working day shortened)
    - Outdoor flag (yes/no), used by weather events
  - Relationships, each with: predecessor, successor, type (FS, SS, or FF), lag (working days), and a **hard/soft** flag
    - Hard = physical logic (you can't pour concrete before the forms are built)
    - Soft = preferred sequence that the player can safely change

**Player edits (before the run and while it runs):**
- Activity duration (working days), between the minimum duration and the normal duration plus 5 working days (proposed)
- Relationship type (FS, SS, or FF)
- Lag (working days, 0 or more)
- Add a relationship (predecessor, successor, type, lag) or remove one. A new relationship is always soft. A relationship that would create a loop is refused.
- Activity planned start (working day). An activity can be pushed later within its float, but never earlier than its logic allows.
- Work week: 5 days (Monday to Friday, the default), 6 days (adds Saturday), or 7 days (adds Saturday and Sunday). Weekend days cost the overtime premium.
- Which locks during the run: finished activities can't be edited. For an in-progress activity, only its remaining duration can be changed.
- All durations, lags, and delays are whole working days.

## Calculations

### Schedule engine (CPM)

The CPM works in working days. A working day is a day the crew works: Monday to Friday, plus Saturday on a 6-day week, or Saturday and Sunday on a 7-day week. The game maps working days to calendar dates using the current work week. The project starts at day 0. An activity with ES = 0 and a duration of 5 is shown to the player as "Day 1 to Day 5".

1. **Forward pass.** ES of an activity = the largest of these over all of its predecessors (and never less than 0 or its player-set planned start):
   - FS: predecessor EF + lag
   - SS: predecessor ES + lag
   - FF: predecessor EF + lag − this activity's duration
   - EF = ES + duration
2. **Project finish** = the largest EF.
3. **Backward pass.** Start every activity with no successors at LF = project finish. LF of an activity = the smallest of these over all of its successors:
   - FS: successor LS − lag
   - SS: successor LS − lag + this activity's duration
   - FF: successor LF − lag
   - LS = LF − duration
4. **Total float** = LS − ES. Activities with total float = 0 are critical and drawn in red.
5. **Recalculate** after every edit and every event, using actual dates for finished and in-progress work.
6. **Scenario rule:** at the start of each scenario (normal durations, 5-day weeks, no events), exactly 8 activities are critical, and the project finishes on working day 35. That leaves 5 working days of float before the day-40 contract date.
7. **No loops:** the relationships must never form a cycle. An added relationship that would create one is refused with a message.

### Cost rules

- **Crashing:** shortening an activity costs its crash rate × working days shortened.
- **Crash balance rule:** crash rates are set so that crashing one critical working day costs about 0.5% to 1.5% of the budget, after subtracting the general conditions it saves.
- **Change fee:** every edit costs a flat $250 (proposed). Edits include duration, relationship type, lag, adding or removing a relationship, planned start, and work week. This represents coordination with subs and follows the team plan that every adjustment costs money.
  - On the Planning screen, edits are free to try. When the player clicks Start, the game charges the fee once for each item that differs from the baseline (net changes). A Reset button returns to the baseline.
  - While the clock runs, every edit is charged when it is applied.
- **Lengthening** an activity saves money: it refunds 50% of the activity's crash rate per working day added (proposed), minus the change fee.
- **Overtime premium:** $ per weekend day worked × weekend days worked.
- **General conditions:** $ per weekday × weekdays from the project start to the actual finish.
- **Liquidated damages:** $ per weekday × weekdays past the contract date.
- **Total cost** = base costs + crash costs − lengthening refunds + change fees + overtime premiums + event costs + general conditions + liquidated damages.
- **Starting budget rule:** each scenario's contract budget is set so that the cost of the baseline schedule (no events, no edits, finishing on working day 35) is 95% of the budget. That leaves 5% contingency.
- All $ amounts are shown rounded to the nearest whole dollar.

### Subcontractor conflicts

- A conflict happens when the player weakens a **hard** relationship and the successor actually starts earlier than that relationship's **original rule** (its original type and lag) allows, measured against the predecessor's **current actual** dates. Weakening means changing its type, cutting its lag, or removing it. Crashing a predecessor legitimately lets its successor start sooner with no penalty.
- The penalty is a delay added to the successor that equals the number of working days it started too early plus 2 working days (proposed).
- Conflict delay is locked. That activity can't be crashed afterward, so the time can't be made up.
- Soft relationships can be changed with no conflict penalty, only the change fee.

### Simulation clock

- The clock moves one whole day at a time. Each working day takes 5 real seconds (proposed), so 8 five-day workweeks take about 200 seconds plus player-controlled pauses. Weekend days that aren't worked are skipped instantly.
- Edits made while the clock runs take effect at the next day tick.
- **Weekly pause:** at the end of each calendar week, the clock pauses and asks "Any changes?" The player can edit while paused. The run resumes only when the player clicks **Continue to next week**; there is no countdown.
- **Event pause:** an unforeseen event stops the clock until the player clicks Continue. The player can edit first.
- The player can also edit while the clock runs. There are no other pauses.

### Random events

Events are generated by a **seeded, location-aware random process** during the attempt. At each calendar-week boundary, draw a Poisson count for each event type with a supported occurrence rate `lambda` for that week's exposure; the probability of `k` events is `e^(-lambda) × lambda^k ÷ k!`. Convert annual rates to the scenario's exposure period and preserve seasonality where the source data allow. Use working-day and activity exposure for work-related events, and calendar-time exposure for natural hazards. Process generated events in order, with a separate event pause for each. This permits zero or multiple events per week and has no fixed minimum or maximum event count. Rates should come from real-world occurrence data, not from a desired gameplay count. The selected U.S. location is fixed for the scenario and shared by both attempts. Replaying a scenario with the same seed reproduces its location and event stream.

| Event | Occurrence model and evidence | Effect (proposed) |
|---|---|---|
| Weather delay | Varies by location, season, and outdoor work exposure. Estimate adverse-weather days from local NOAA records using the U.S. Army Corps of Engineers' construction weather-delay guidance. | +1 to 3 working days to one in-progress outdoor activity |
| Material lead time | No reliable public event-count rate per project-week is established yet. The AGC 2024 survey is a national indicator of reported supply-chain delays, not a direct event rate. | One unstarted activity's earliest start becomes today + 3 to 7 working days |
| Trade damage / rework | Public rework research reports cost and schedule impacts, but not a comparable event count per project-week. Occurrence rate is not calibrated yet. | +2 to 4 working days to one in-progress or just-finished activity, and +$1,000 to $5,000 |
| Major regional hazard disruption | Varies by location and hazard. FEMA's National Risk Index provides annualized hazard frequencies by geography; these are hazard-occurrence rates, not direct probabilities of a construction-site shutdown. | +5 working days to every in-progress activity, and +$10,000 |
| Catastrophic site loss or evacuation | Replaces “Judgement Day.” Use location-specific hazard data, with a separately defined threshold for a disaster that destroys the project or makes work impossible. Hazard-frequency data alone do not establish this consequence's probability. | The attempt ends immediately with 0 points |

**Rate sources and limits:**
- The NOAA [Global Historical Climatology Network Daily](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) provides local daily weather observations. U.S. Army Corps of Engineers [ER 415-1-15](https://www.publications.usace.army.mil/Portals/76/Publications/EngineerRegulations/ER_415-1-15.pdf) calls for monthly anticipated adverse-weather baselines based on NOAA or similar data for the project location, using the last 10 years when available; an actual adverse-weather delay day must prevent work on critical activities for at least 50% of the scheduled workday.
- The [FEMA National Risk Index](https://www.fema.gov/about/openfema/data-sets/national-risk-index-data) defines annualized frequency as expected hazard frequency or probability per year. It describes hazard occurrence, not the chance that this particular project is destroyed or shut down.
- The [AGC 2024 Construction Outlook survey](https://www.agc.org/sites/default/files/users/user21902/2024_Outlook_National_FINAL.pdf) reports that 34% of respondents cited project delays due to supply-chain availability, down from 63% in 2023. This respondent-level survey result does not specify event counts per project-week, so it is context rather than a weekly probability.
- The [Navigant Construction Forum rework report](https://www.cmaanet.org/sites/default/files/resource/Impact%20of%20Rework%20on%20Construction.pdf) reports a median direct rework cost of 4.03% across the studies it reviewed, with a higher estimated range when indirect costs are included. Those impact shares are not rework-event frequencies.
- Do not present a single fixed national weekly chance as a real-world probability. Until comparable event-count data are found, label material-delay and rework occurrence rates as uncalibrated rather than inventing values. Event effects and cost ranges remain proposed gameplay values.

- **Location sampling:** use a documented set of U.S. project locations with usable local hazard and weather data. The sampling frame and weighting method must be recorded before implementation.
- **Event count:** convert supported source rates to the exposed work period and use the seeded Poisson count process above. Weather and natural-hazard rates vary with location and scenario dates. Material-delay and rework rates remain uncalibrated until comparable occurrence data are found; do not treat the former proposed percentages as real-world odds.
- **Calibration status:** the location sampling frame, material-delay and rework rates, and the threshold/rate for catastrophic site loss or evacuation remain open. Do not enable uncalibrated event types with silent default probabilities or present the event model as fully calibrated until those are resolved.
- **No valid target:** if an event has no eligible activity, that event has no effect.
- **Attempt 2** uses the same scenario location and event stream as attempt 1 so the player can improve their strategy. The catastrophic site-loss or evacuation event never occurs on attempt 2, preserving the design-review decision that the game-ending event cannot repeat.
- Event delays are added to the affected activity's duration, and the CPM recalculates. The player can then crash or re-sequence to recover.

### Scoring

For each attempt:
- **Days early** E = weekdays (Monday to Friday) from the actual finish date to the contract date. Negative means late. A finish on a Saturday or Sunday counts as the Friday before it. Counting weekdays keeps the score fair when a player works weekends.
- **Schedule points** = 50 + 5 × E, kept between 0 and 100.
- **Budget variance** V = (budget − total cost) ÷ budget × 100 (percent). Negative means over budget.
- **Budget points** = 50 + 5 × V, kept between 0 and 100 and rounded to the nearest whole point.
- **Attempt score** = schedule points + budget points (0 to 200). Finishing exactly on time and exactly on budget scores 100.
- **Project score** = the better of the player's 2 attempts for that selected concept-and-activity-set combination.
- **Final score** = sum of the 3 selected project scores (0 to 600).
- All points are whole numbers.

### Scenarios

The player chooses one of the following sectors. Each sector has four different project concepts, and each concept has three distinct activity-set variants drawn from a larger, concept-specific activity catalog:

| Sector | Project concepts |
|---|---|
| Residential | New single-family home; townhouse row; low-rise apartment building; occupied-home addition and renovation |
| Commercial | Retail tenant improvement; office tenant fit-out; restaurant build-out; outpatient medical clinic fit-out |
| Industrial | Single-story CMU industrial storage building; distribution warehouse; light manufacturing facility; food-processing facility |
| Heavy civil | Parking lot and site utilities; roadway widening; bridge replacement; water-main replacement |

Each activity catalog must contain more than 15 compatible activities so constrained sampling can produce three different 12-to-15-activity sets. Each set is a complete, prevalidated scenario-data fixture with its own activity details and relationship graph; do not generate arbitrary unvalidated combinations during play. Use a recorded content-generation seed to make set creation repeatable, and the game seed to select among a concept's three sets and draw the three project combinations. Project combinations are drawn uniformly without replacement within a game, but the same concept may recur with a different set. Repeats between separate games are allowed.

Each of the 48 activity-set fixtures must have a 40-weekday contract, a baseline finish on working day 35, exactly 8 critical activities, and satisfy the crash balance rule. Draw order does not imply increasing difficulty. The 3 selected projects each receive 2 attempts; the final score remains the sum of the best attempt for each selected project, out of 600.

### Starter activity-list examples

These existing lists are starter content for three project concepts, not final activity catalogs or the three validated variants. Expand each concept's catalog and author its three distinct activity sets before its data is considered complete.

**Commercial — Retail tenant improvement:**
   1. Remove existing interior finishes and non-load-bearing partitions
   2. Lay out new partition locations
   3. Install metal-stud partition framing
   4. Install plumbing rough-in
   5. Install electrical rough-in
   6. Install HVAC ductwork and condensate piping
   7. Inspect above-ceiling mechanical, electrical, and plumbing work
   8. Hang, tape, and finish drywall
   9. Install suspended ceiling grid and ceiling tiles
   10. Prime and paint interior walls
   11. Install flooring
   12. Install doors, frames, and hardware
   13. Install lighting and plumbing fixtures
   14. Complete final inspections and correct punch-list items
**Industrial — Single-story CMU industrial storage building:**
   1. Survey and stake the building footprint
   2. Clear and grub the building pad
   3. Excavate footing trenches
   4. Form and reinforce concrete footings
   5. Inspect and pour concrete footings
   6. Backfill and compact footing trenches
   7. Install slab base, vapor retarder, and reinforcement
   8. Place and finish the slab-on-grade
   9. Lay, reinforce, and grout CMU walls
   10. Erect roof joists and install roof decking
   11. Install roofing membrane and flashing
   12. Install exterior doors, frames, and hardware
   13. Install electrical conduit, panelboards, and lighting
   14. Construct the asphalt access apron and parking area
   15. Complete final inspections and correct punch-list items
**Heavy civil — Parking lot and site utilities:**
   1. Survey and stake utility and paving limits
   2. Install erosion and sediment controls
   3. Clear and grub the site
   4. Excavate and rough-grade the site subgrade
   5. Install storm-drain pipes, inlets, and manholes
   6. Install the potable-water main and service connections
   7. Inspect and pressure-test underground utilities
   8. Backfill and compact utility trenches
   9. Proof-roll and compact the pavement subgrade
   10. Place and compact aggregate base course
   11. Construct concrete curb and gutter
   12. Place asphalt binder and surface courses
   13. Install pavement markings and traffic signs
   14. Restore disturbed areas with topsoil and landscaping
   15. Complete final inspection and correct punch-list items

### Completed first concept: Residential — New single-family home

This is the first complete, pre-code concept fixture. Its catalog and all three activity sets are explicit and fixed; runtime does not sample arbitrary activity combinations. The recorded content-authoring seed is `20261206`; the committed IDs and memberships below are authoritative.

**Project data shared by all three sets:**

- **Name:** New single-family home
- **Description:** Build a detached, wood-framed single-family residence with typical site preparation, foundation, dry-in, mechanical/electrical/plumbing rough-in, finishes, and final inspection.
- **Fixture-validation location:** Phoenix, Maricopa County, Arizona. This is the location anchor for validating these content fixtures, not a completed location-sampling frame or an event-rate claim. Gameplay location sampling remains subject to the location-frame and weighting work in Random events.
- **Contract start:** Monday, March 1, 2027
- **Contract duration/date:** 40 weekdays; Friday, April 23, 2027 is the 40th working date when the start date is working day 1.
- **Baseline work week:** 5 days (Monday–Friday)
- **Contract budget:** $100,000
- **General conditions:** $1,000 per weekday
- **Overtime premium:** $500 per weekend day worked (fixture value)
- **Liquidated damages:** $1,000 per weekday late (fixture value)
- **Change fee:** $250 per edit, as proposed in Cost rules
- **Baseline finish:** working day 35, Friday, April 16, 2027
- **Baseline budget check:** Each set has $60,000 in activity base costs plus 35 × $1,000 general conditions = $95,000, exactly 95% of the $100,000 budget. No crash, change, overtime, event, or late costs are included.
- **Crash-balance check:** Each critical activity costs $2,000 per day shortened. A one-day reduction saves $1,000 in general conditions, so the net cost is $1,000, or 1% of the contract budget.

**Candidate activity catalog:** The three sets each contain the eight common activities C01–C08 and a different group of four optional activities. The catalog therefore has 20 activities; each complete set has 12.

| ID | Activity | Normal / minimum duration (working days) | Base cost | Crash cost per day shortened | Outdoor |
|---|---|---:|---:|---:|---|
| C01 | Mobilize and establish temporary facilities | 3 / 2 | $1,000 | $2,000 | Yes |
| C02 | Clear, grub, and rough-grade the building pad | 4 / 3 | $5,000 | $2,000 | Yes |
| C03 | Excavate for utilities and install underground services | 4 / 3 | $8,000 | $2,000 | Yes |
| C04 | Form, reinforce, and inspect footings | 5 / 4 | $10,000 | $2,000 | Yes |
| C05 | Place footings, build foundation walls, and backfill | 5 / 4 | $7,000 | $2,000 | Yes |
| C06 | Frame the house and dry in the roof | 6 / 5 | $18,000 | $2,000 | Yes |
| C07 | Complete MEP rough-ins, insulation, and inspections | 5 / 4 | $5,000 | $2,000 | No |
| C08 | Install interior finishes and fixtures; complete final inspection | 3 / 2 | $2,000 | $2,000 | No |
| X01 | Install erosion and sediment controls | 2 / 1 | $1,000 | $500 | Yes |
| X02 | Construct the temporary site entrance | 2 / 1 | $1,000 | $500 | Yes |
| X03 | Set up temporary power and water service | 3 / 2 | $1,000 | $500 | Yes |
| X04 | Prepare the driveway and entry apron | 2 / 1 | $1,000 | $500 | Yes |
| X05 | Apply the post-foundation termite treatment | 2 / 1 | $1,000 | $500 | Yes |
| X06 | Construct a detached patio slab | 4 / 3 | $1,000 | $500 | Yes |
| X07 | Seal exterior wall penetrations | 1 / 1 | $1,000 | $0 | Yes |
| X08 | Install exterior door weatherstripping | 1 / 1 | $1,000 | $0 | Yes |
| X09 | Set the mailbox pad and address marker | 2 / 1 | $1,000 | $500 | Yes |
| X10 | Install gutters and downspouts | 2 / 1 | $1,000 | $500 | Yes |
| X11 | Construct the HVAC condenser pad | 2 / 1 | $1,000 | $500 | Yes |
| X12 | Install the boundary fence gate | 2 / 1 | $1,000 | $500 | Yes |

**Common critical-path relationships:** All are hard FS relationships with zero lag:

| Predecessor | Successor | Type | Lag | Hard/soft |
|---|---|---|---:|---|
| C01 | C02 | FS | 0 | Hard |
| C02 | C03 | FS | 0 | Hard |
| C03 | C04 | FS | 0 | Hard |
| C04 | C05 | FS | 0 | Hard |
| C05 | C06 | FS | 0 | Hard |
| C06 | C07 | FS | 0 | Hard |
| C07 | C08 | FS | 0 | Hard |

Each set adds the following zero-lag FS relationship for each of its four X activities. These edges have no successors on the X activity, so they do not extend the C01–C08 chain:

| Set ID | Additional predecessor → successor relationships (type FS, lag 0) |
|---|---|
| SFH-01 | C01 → X01 (Hard); C01 → X02 (Soft); C01 → X03 (Soft); C02 → X04 (Soft) |
| SFH-02 | C04 → X05 (Hard); C05 → X06 (Hard); C07 → X07 (Hard); C07 → X08 (Soft) |
| SFH-03 | C02 → X09 (Soft); C06 → X10 (Hard); C03 → X11 (Soft); C01 → X12 (Soft) |

**The three validated activity sets:**

| Set ID | Included activities |
|---|---|
| SFH-01 — Site setup and access | C01–C08, X01–X04 |
| SFH-02 — Foundation and exterior details | C01–C08, X05–X08 |
| SFH-03 — Site completion and exterior work | C01–C08, X09–X12 |

**Fixture validation:** In every set, the common chain durations are 3 + 4 + 4 + 5 + 5 + 6 + 5 + 3 = 35 working days. The longest additional activity finishes by working day 33, so each set finishes on day 35 with exactly the eight C activities critical. Each set has 12 distinct activities, a 40-weekday contract, and an acyclic graph. Every single-day crash of a critical activity reduces the project finish by one working day and has a net cost of 1% of the contract budget after the saved general conditions. The three sets have equal base cost and are distinct by activity membership and relationship graph.

The fixture's location anchor and event-target flags do not resolve the global location sampling frame or the uncalibrated material-delay, rework, and catastrophic-event rates. Those remain governed by the Random events section; no probability is inferred from this fixture.

## Outputs

- Gantt chart: one bar per activity, with critical activities in red **and** marked with a "CP" label and a bold outline, so they're readable without color. Also: float shown as a thin line after non-critical bars with its length in working days, relationship arrows, a "today" line during the run, weekend days shaded, and the contract date marked.
- Current work week (5, 6, or 7 days) and weekend days worked so far.
- Selected U.S. project location.
- Project finish: forecast and actual (working day and calendar date) vs. the contract date, with days early or late.
- Cost: cost to date and forecast total cost ($) vs. the contract budget, with $ and % over or under.
- Cost breakdown: base, crashing, lengthening refunds, change fees, overtime, events, general conditions, liquidated damages ($, whole dollars).
- Event log: each event with its week, what it hit, and its time (working days) and cost ($) impact.
- Scores: schedule points, budget points, attempt score, best project score, and final score (out of 600).

## Screens

Look: simple and clean, more polished than ThatPMGame. That means flat modern colors, plenty of white space, a readable sans-serif font, and red for critical work only. No cluttered borders or bright yellow banners.

1. **Home:** game title, Play, How to Play, the 4 sector choices, and each sector's best score so far.
2. **How to Play:** short explanation of the goal, FS/SS/FF, lag, float, crashing, the events, and scoring.
3. **Planning (before the run):** selected sector, project concept, activity-set variant, selected U.S. project location, contract date, and budget on top. Gantt chart in the middle. Below it an activity table with editable duration, relationship, lag, and planned start, plus Add and Remove relationship controls and a work-week selector (5, 6, or 7 days). A cost panel shows the fees that clicking Start will charge for net changes. **Reset** and **Start** buttons.
4. **Running:** the same layout with a day counter and a moving today line. Edits are still allowed; each shows its cost and takes effect at the next day tick. The table layout stays fixed while the clock runs so rows don't jump. Two pop-ups:
   - Weekly pop-up: "Week N done. Any changes?" with a **Continue to next week** button and no countdown
   - Event pop-up: what happened and its impact, with a Continue button
5. **Results (after each attempt):** finish vs. contract, cost vs. budget with the breakdown, points, and the event log. Buttons: **Try Again** (if attempt 2 is left) or **Next Project** (to play the next drawn combination).
6. **Final Score:** the three selected project scores and the total out of 600, plus Play Again.

## Platform and structure

- **Web app:** a single `index.html` (HTML, CSS, and JavaScript in one file) hosted on GitHub Pages. No server, no login.
- Sector, concept, activity-catalog, and validated activity-set data are stored as JavaScript objects inside `index.html`.
- Best scores are saved in the browser's localStorage, so they're lost if the player clears their browser data.
- The CPM, cost, event, and scoring rules are separate JavaScript functions that can be called from the browser console for validation.
- **Hidden test mode:** `index.html?seed=123&speed=fast` sets the game seed (including sector-specific project/set draws) and runs the clock fast, so validation runs are quick and repeatable.
- Repository files:
  - `index.html`: the game
  - `spec.md`: this spec
  - `README.md`: what it is, how to play, screenshots, link, contributions, sources
  - `AGENTS.md` / `CLAUDE.md`: team rules for every teammate's AI agent
  - `prompts.md`: prompt log
  - `chats/`: each teammate's exported agent chats
  - `screenshots/`: images used in the README

## Out of scope

- User accounts, online leaderboards, and multiplayer
- Assigning crews or resources, and resource leveling
- Holidays (no holiday calendar; weekend work is in scope as the 6- and 7-day work week options)
- Saving and resuming a scenario partway through
- Phone layouts (laptop and desktop browsers only)
- Sound and music
- Player-made custom scenarios

## Team workflow

| Area | Owner |
|---|---|
| Schedule engine: CPM math, relationships, lags, crashing, cost rules, subcontractor conflicts, clock | JD Wilson |
| Random events, scoring, scenario data (4 sectors, 16 concepts, 48 activity-set variants) | Andrew Rice |
| Screens, Gantt chart drawing, look and feel, How to Play text | Harrison Coy |
| Validation cases and results | Everyone: each owner validates their own area |
| README, screenshots, contribution report | Everyone |

- Pull before starting. Say in the group chat what you're working on. Push after every change that passes validation.
- Only one person edits `spec.md` at a time. Pull first, and push as soon as you're done.

## Design review

The agent reviewed the spec on 2026-12-02 (no code written). The whole team decided each suggestion together. Every decision below has been applied to the sections above, subject to the later scenario-library update.

| # | Suggestion | Decision |
|---|---|---|
| 1 | No scenario data exists yet. Fully define the first project before building. | **Accept, updated by the scenario-library decision below.** The first project concept, including all 3 activity-set variants, will be fully defined before any code. |
| 2 | Outputs need calendar dates, but there's no calendar start date. | **Accept.** Each scenario has a fixed calendar contract start date; players move only individual activities' planned starts. |
| 3 | Removing relationships was mentioned under conflicts but not allowed under Player edits. | **Change.** Players can add and remove relationships, too. Added relationships are soft, and loops are refused. |
| 4 | The conflict check was ambiguous. | **Accept.** Check the original rule (type + lag) against the predecessor's current actual dates. |
| 5 | Events with no valid target, and when lead time starts counting, weren't defined. | **Accept at the time.** No valid target means no event that week. Lead time sets earliest start = today + N working days. |
| 6 | How events are rolled wasn't defined. | **Accept at the time.** One roll at the end of each week; no event about 46.5% of weeks. Superseded by the subsequent event-design update below. |
| 7 | Judgement Day at 0.5% per week gives about a 21% chance of a zero attempt per game. | **Change at the time.** About once every 100 games (0.02% per week). Still 0 points for that attempt. Superseded by the subsequent event-design update below. |
| 8 | Zero-float baselines plus random delays (about 13.6 working days if all critical) may make the game unwinnable. | **Change.** Baselines finish 5 working days before the contract date. Players can also switch to 6- or 7-day work weeks at an overtime premium. Weekend work was removed from Out of scope, and scoring now counts weekdays. |
| 9 | Schedule and budget points weren't tied together, so crashing could be always or never worth it. | **Accept.** Crashing one critical day costs about 0.5% to 1.5% of the budget, net of general conditions saved. Added as a property check. |
| 10 | Fees on the Planning screen punished experimenting. | **Accept.** Planning edits are charged once per net change at Start, with a Reset button. Every edit is charged while running. |
| 11 | Lengthening an activity had no benefit. | **Change.** Lengthening refunds 50% of the crash rate per working day added. |
| 12 | Should attempt 2 have the same events, and could Judgement Day repeat? | **Accept (same events).** Attempt 2 repeats attempt 1's events, but Judgement Day never happens on attempt 2. |
| 13 | Manual testing at 2 seconds per day with random events is slow. | **Accept.** Hidden `?seed=…&speed=fast` test mode, plus separate CPM, cost, event, and scoring functions. |
| 14 | Partial days weren't defined. | **Accept.** The clock moves in whole days; edits apply at the next tick. |
| 15 | Red-only critical bars are hard for color-blind players. | **Accept.** CP label and bold outline on critical bars; float shown in working days. |
| 16 | Editing while the clock runs could make rows jump. | **Accept.** The table layout stays fixed while running. |
| 17 | Rounding was defined only for budget points. | **Accept.** Whole dollars and whole points everywhere. |
| 18 | Players need more time to review weekly progress, and auto-resume can interrupt that review. | **Change.** Normal workdays take 3 seconds (about 15 seconds per five-day week). Weekly reviews remain paused until the player clicks **Continue to next week**, including in fast-test mode. |
| 19 | A 3-second workday still doesn't give players enough time to react to project changes. | **Change.** Normal workdays take 5 seconds (about 25 seconds per five-day week); weekly reviews still wait for the player's **Continue to next week** click. Fast-test mode remains fast. |

### Subsequent event-design update

On 2026-12-02, Andrew Rice requested a randomized U.S. location per scenario (shared by both attempts), location-sensitive event rates, and zero or more events with no weekly or per-attempt cap. This supersedes the single-roll and no-valid-target wording in suggestions 5 and 6, and the fixed Judgement Day probability in suggestion 7. A no-target event has no effect, but other valid events in that week may still occur. The game-ending event is now a real-world catastrophic site loss or evacuation, while the prior decision that it does not occur on attempt 2 is retained.

### Subsequent sector and scenario-library update

On 2026-12-02, Andrew Rice requested four construction sectors, four project concepts per sector, and three randomly selected activity-set variants per concept to reduce repetition. The game retains three project slots and two attempts per project. The player selects a sector; the game draws three distinct concept-and-set combinations without replacement. A concept may repeat in a game only with a different activity set. Both attempts reuse the selected activity set, and repeats across separate games are allowed. The 16 project concepts are named in the Scenarios section; each concept's larger activity catalog and three validated subsets remain to be authored.

## Validation plan

Run these cases with working-time values measured from day 0, as defined in the schedule engine. Independently hand-calculate the expected values before comparing them with the game.

### Validation cases

1. **CPM forward and backward passes with mixed relationships**
   - **Inputs:** Activities A (duration 4), B (3), C (5), D (2), and E (2), all in working days. No planned starts. Relationships: A to B (FS, lag 1); A to C (SS, lag 2); B to D (FF, lag 1); C to D (FS, lag 0). E has no relationships.
   - **Expected outputs:**

     | Activity | ES | EF | LS | LF | Total float |
     |---|---:|---:|---:|---:|---:|
     | A | 0 | 4 | 0 | 4 | 0 |
     | B | 5 | 8 | 5 | 8 | 0 |
     | C | 2 | 7 | 2 | 7 | 0 |
     | D | 7 | 9 | 7 | 9 | 0 |
     | E | 0 | 2 | 7 | 9 | 7 |

     Project finish = working day 9. A, B, C, and D are critical.
   - **Source:** U.S. GAO, *Schedule Assessment Guide* (GAO-12-120G), [official PDF](https://www.gao.gov/assets/gao-12-120g.pdf), for CPM forward/backward passes, float, and FS/SS/FF relationship meanings. The expected dates above are independently calculated from this spec's equations.

2. **Cost total and attempt score**
   - **Inputs:** Contract duration 40 working days; budget $20,000; base cost $9,000; actual finish at working day 42; crash 2 working days at $300 per day; 2 edits at $250 each; event cost $1,200; general conditions $250 per working day; liquidated damages $400 per late working day.
   - **Expected outputs:** (5-day work weeks, so working days = weekdays.) Attempt cost is $9,000 + $600 crashing + $500 change fees + $1,200 events + (42 × $250) general conditions + (2 × $400) liquidated damages = $22,600. The attempt is 2 working days late, so schedule points = 40. Budget variance = ($20,000 − $22,600) ÷ $20,000 × 100 = −13%; budget points clamp to 0. Attempt score = 40.
   - **Source:** The Cost rules and Scoring sections in this spec; the arithmetic is independently checked by hand.

3. **Seeded event repeatability**
   - **Inputs:** Use the same committed sector and scenario-data fixtures (record their IDs with the test result), game seed 270, and no player edits. Run the same game twice, then compare each project's attempts 1 and 2.
   - **Expected outputs:** Replaying the game seed in the same sector produces the same ordered 3 concept-and-activity-set combinations. The combinations are distinct within the game, though a concept may appear more than once with different sets. Each project's attempts reuse its selected activity set and U.S. location. Replaying each project's derived scenario seed produces the same ordered event records, including week, type, target, time impact, and cost impact. A valid run may have no events or multiple events in one week. Attempt 2 reuses the event stream except that the catastrophic site-loss or evacuation event is suppressed. Events with supported rates obey their source-backed rates and target eligibility; uncalibrated event types have no statistical frequency assertion.
   - **Source:** The Random events section and its linked NOAA, USACE, FEMA, AGC, and rework sources. For weather and natural hazards, compare simulated frequencies with the documented location/date rates over a sufficiently large seeded sample; material-delay and rework frequency tests remain pending comparable event-count data.

### Property checks and edge cases

- For every activity, EF = ES + duration and total float = LS − ES. Forward-pass dates respect all predecessor constraints and the player-set planned start; backward-pass dates use the most restrictive successor constraint.
- Check multiple predecessors, multiple successors, tied critical paths, a terminal activity with no successors, positive float, and a planned start later than the logic-driven start.
- Check that schedule and budget points stay between 0 and 100, attempt scores between 0 and 200, and final scores between 0 and 600. Include exact on-time/on-budget scoring (100 points), and inputs that exercise both score caps.
- Check zero late days produce no liquidated damages, lengthening refunds 50% of the crash rate per working day added, and general conditions use weekdays from start to actual finish.
- Check a finish on a Saturday or Sunday scores as the Friday before it, and weekend days worked are charged the overtime premium.
- Check Planning-screen fees are charged once per net change at Start, and Reset returns to the baseline with $0 in fees.
- Check an added relationship that would create a loop is refused, and nothing changes.
- Check the crash balance rule: crashing one critical working day costs 0.5% to 1.5% of the budget after the general conditions it saves.
- Exercise each event type with a controlled test draw, including its eligible target and allowed time/cost range. Confirm an event with no eligible target does nothing. Confirm the catastrophic site-loss or evacuation event ends the attempt with 0 points and never happens on attempt 2.
- Confirm seeded event generation can produce zero events and multiple events in a week, with no fixed weekly or per-attempt cap. Validate empirical frequencies over a documented large sample only for event types with supported rates; do not assign sample-frequency targets to uncalibrated event types.
- Once scenario data are written, verify each scenario has 12 to 15 activities, finishes on working day 35 before edits or events, and has exactly 8 critical activities.
- Verify the scenario library has 4 sectors, 4 distinct concepts per sector, and exactly 3 distinct activity-set variants per concept (48 combinations total). Each concept's candidate catalog has more than 15 compatible activities, and each variant contains 12 to 15 distinct activities sampled from that catalog.
- Validate all 48 activity-set fixtures independently: each has a valid relationship graph with no loops, exactly 8 critical activities, a baseline finish on working day 35, a 40-weekday contract, and the required crash balance.
- For a fixed sector and game seed, verify the same 3 ordered concept-and-set combinations are drawn. Confirm no exact combination repeats within a game, while repeated concepts with different sets are allowed. Confirm both attempts reuse the same selected set and that a new game may repeat earlier combinations.

**Resolved in the design review:** an event with no eligible target does nothing that week (#5). **Still open:** the exact seeded event list is deferred until the random-number algorithm is selected.
