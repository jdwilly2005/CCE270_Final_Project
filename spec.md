# Spec: Construction Schedule Game (working title)

## Purpose

A browser game that teaches construction scheduling. At the start of a game, the player selects a construction sector. The game draws three distinct project/activity-set combinations from that sector's library. For each project, the player manages a CPM schedule of 12 to 15 activities on an 8-week (40-working-day) project, responds to a clearly labeled NOAA weather proxy for critical outdoor work, and tries to finish on or before the contract date and under the contract budget.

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
- Scenario selection is seeded and repeatable: the same sector and game seed produce the same 3 ordered combinations. Both attempts for a project reuse its selected concept, activity set, location, and date-specific weather stream.
- Derive separate deterministic random streams for project/set selection, project location, and weather generation from the game seed so weather draws cannot change which projects were selected.
- The full library contains 4 sectors × 4 concepts per sector × 3 activity sets per concept = 48 concept-and-activity-set combinations.
- The first project concept's complete data, including all 3 activity sets, will be fully defined before any code is written.
- Each selected project has:
  - Project name and description
  - Illustrative U.S. project location (city and state), uniformly sampled once per project from four NOAA weather-reference stations and reused for both attempts. The scenario seed fixes the selected location. This four-location frame is not nationally representative and has no project-frequency weighting.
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
    - Outdoor flag (yes/no), used to determine whether a weather-proxy event can affect the activity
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
3. **Backward pass.** Start every activity with no successors at LF = project finish. LF of an activity = the smallest of the project finish and these over all of its successors:
   - FS: successor LS − lag
   - SS: successor LS − lag + this activity's duration
   - FF: successor LF − lag
   - LS = LF − duration
4. **Total float** = LS − ES. Activities with total float of 0 or less are critical and drawn in red. Float can go negative during a run when started work can no longer satisfy a relationship, for example when the predecessor of a started FF successor is lengthened.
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

- The clock moves one whole day at a time. Each working day takes 4 real seconds, so a five-day workweek takes 20 seconds. A baseline project finishing on working day 35 takes about 140 seconds (2 minutes 20 seconds) of active time; a full 40-working-day contract takes about 160 seconds (2 minutes 40 seconds), plus player-controlled pauses. Weekend days that aren't worked are skipped instantly.
- Edits made while the clock runs take effect at the next day tick.
- **Weekly pause:** at the end of each calendar week, the clock pauses and asks "Any changes?" The player can edit while paused. The run resumes only when the player clicks **Continue to next week**; there is no countdown.
- **Event pause:** an unforeseen event stops the clock until the player clicks Continue. The player can edit first.
- The player can also edit while the clock runs.
- **Manual pause:** a **Pause** button on the Running screen stops the clock until the player clicks **Resume**. There are no other pauses.

### Random events

Only the weather-proxy event is enabled. For each project workday, the game independently samples a deterministic Bernoulli outcome using the selected location's observed monthly frequency of qualifying weather days: `qualifying NOAA observation days / valid NOAA observation days`. The draw is keyed by scenario seed and calendar date, so the same project date has the same weather outcome on both attempts. The weather proxy may occur zero or multiple times over a project; there is no fixed weekly or per-project cap. Independent daily draws do not reproduce storm sequences or weather clustering.

A qualifying proxy day is one on which NOAA daily precipitation is at least **0.10 inches** or snowfall is at least **1.0 inch**. These thresholds are modeling assumptions, not universal construction stoppage thresholds. If a qualifying proxy day occurs while critical outdoor work is in progress, one such activity receives a **1-working-day** delay and the player reviews the event before the workday proceeds. If no critical outdoor activity is in progress, the event has no schedule effect. No event cost is added.

NOAA observations are weather conditions, not observed construction stoppages or lost workdays. The one-day critical-activity impact is an educational proxy and must not be presented as a measured project delay. The [U.S. Army Corps of Engineers' ER 415-1-15](https://www.publications.usace.army.mil/Portals/76/Publications/EngineerRegulations/ER_415-1-15.pdf) describes local monthly adverse-weather baselines and requires an actual adverse-weather delay day to prevent work on critical activities for at least 50% of the scheduled workday; the game's fixed thresholds do not establish that criterion.

**Illustrative location frame and data:** The game uniformly samples one of these four stations per project. This is a demonstration frame only, not a nationally representative sample of U.S. construction projects; it has no regional project weights.

| City and state | NOAA GHCN-Daily station | Qualifying / valid observation days, Jan–Dec |
|---|---|---|
| Phoenix, Arizona | `USW00023183` | 21/310, 20/283, 17/310, 4/300, 0/310, 5/300, 17/310, 25/310, 12/300, 13/310, 10/300, 21/310 |
| Atlanta, Georgia | `USW00013874` | 80/310, 67/283, 76/310, 52/300, 63/310, 82/300, 76/310, 77/310, 39/300, 42/310, 50/300, 67/310 |
| Seattle, Washington | `USW00024233` | 131/310, 109/283, 108/310, 76/300, 50/310, 42/300, 10/310, 15/310, 42/300, 85/310, 136/300, 140/310 |
| Minneapolis, Minnesota | `USW00014922` | 30/310, 36/283, 51/310, 71/300, 71/310, 70/300, 64/310, 80/310, 50/300, 47/310, 36/300, 50/310 |

The counts summarize NOAA [Global Historical Climatology Network Daily (GHCN-Daily)](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) `PRCP` and `SNOW` observations from **2016 through 2025**, inclusive. Within each station/month, a date was counted once if either measure met its threshold; only observations with blank quality flags were included. The monthly denominator is the number of valid station observations. The same data are historical and do not forecast future weather.

**Disabled event types:** Material lead-time delays, trade damage/rework, regional hazards, and catastrophic site loss or evacuation are not generated or offered as player-facing controls. The AGC supply-chain survey does not provide project-week event counts; rework cost-impact studies do not establish occurrence rates; and FEMA hazard frequencies do not equal project shutdown or destruction probabilities. Keep these event types disabled until suitable occurrence and consequence data support calibrated models.

Controlled weather injection and accelerated-clock controls exist only on the separate `qa.html` developer page. They are not shown in the player interface.

### Scoring

For each attempt:
- **Days early** E = weekdays (Monday to Friday) from the actual finish date to the contract date. Negative means late. It is used for liquidated damages and the on-time/late result. A finish on a Saturday or Sunday counts as the Friday before it.
- **Schedule improvement** D = weekdays from the normalized actual finish date to the fixture's baseline finish date. Positive means the player finished before baseline; negative means the player finished after baseline. A Saturday or Sunday finish counts as the Friday before it.
- **Schedule score adjustment** S = D if the player finishes before baseline; 0 if the player finishes between baseline and the contract date; or E if the player finishes late to contract (E is then negative).
- **Schedule points** = 50 + 10 × S, kept between 0 and 100. Finishing between the day-35 baseline and day-40 contract date earns 50 points; each working day before baseline earns 10 more points; each working day late beyond the contract date loses 10 points. The unchanged baseline therefore no longer earns 75 schedule points automatically, while an exact contract-date and exact-budget attempt still earns 100 total points.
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

#### Step 6 implementation status

The current prototype retains the three explicit single-family fixtures and builds the other 15 concepts from fixed concept definitions using content-generation seed `20261207`. Each generated concept has a deterministic 20-activity catalog and three distinct 12-activity variants. `validateScenarioLibrary()` runs at startup and checks all 48 fixtures for sector and concept counts, 40-weekday contracts, unique set membership, valid relationship graphs, baseline finish, critical-activity count, base-cost balance, and one-day crash balance. The generated definitions are reproducible, but remain provisional gameplay content rather than independently researched project estimates.

The game accepts `?seed=<integer>` for repeatable project draws; ordinary new games use a fresh seed. The same seed and sector reproduce the same ordered set of three distinct concept-and-activity-set combinations and their sampled locations. Best final scores are stored in browser local storage separately for each sector. The four-location NOAA frame is illustrative and not nationally representative. NOAA weather observations drive a one-workday critical-outdoor-work proxy; the proxy is not a measured construction stoppage. Material, rework, regional-hazard, and catastrophic events remain disabled. The other 15 concepts still use deterministic generated content and provisional estimates, not independently researched project estimates.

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
- **Fixture-validation location:** Phoenix, Arizona. This is the location anchor for validating these content fixtures, not a gameplay location or an event-rate claim.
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

The fixture's location anchor and event-target flags do not make the fixture's generated activity estimates empirically validated. Gameplay weather rates come from the separate four-station NOAA frame in the Random events section; no event probability is inferred from this fixture.

## Outputs

- Gantt chart: one bar per activity, with critical activities in red **and** marked with a "CP" label and a bold outline, so they're readable without color. Also: float shown as a thin line after non-critical bars with its length in working days, a "today" line during the run, and the contract date marked.
- Current work week (5, 6, or 7 days) and weekend days worked so far.
- Selected U.S. project location.
- Project finish: forecast and actual (working day and calendar date) vs. the contract date, with days early or late.
- Cost: forecast total cost ($) during planning and the run, and total cost ($) vs. the contract budget on Results.
- Cost breakdown: base, crashing, lengthening refunds, change fees, overtime, events, general conditions, liquidated damages ($, whole dollars).
- Event log: each event with its date, what it hit, and its time (working days) and cost ($) impact.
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
- **Separate QA page:** `qa.html` embeds the player game in fast, seeded mode and exposes controlled weather injection and validation controls outside the player interface.
- Repository files:
  - `index.html`: the game
  - `qa.html`: developer-only test harness, separate from the player UI
  - `spec.md`: this spec
  - `README.md`: what it is, how to play, screenshots, link, contributions, sources
  - `AGENTS.md` / `CLAUDE.md`: team rules for every teammate's AI agent
  - `prompt-logs/`: one prompt log per team member
  - `prompts.md`: the earlier shared log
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
| 20 | A 5-second workday still moves too quickly, and the untouched day-35 baseline earns 75 schedule points. | **Change.** Normal workdays take 10 seconds (50 seconds per five-day week). Schedule points start at 50 between the day-35 baseline and day-40 contract date, add 10 per working day before baseline, and subtract 10 per working day late beyond contract. This preserves 100 total points for an exact contract-date and exact-budget attempt. Weekly reviews remain player-controlled; fast-test mode remains fast. |
| 21 | A 10-second workday is too long; a 20-second workweek is preferred. | **Change.** Normal workdays take 4 seconds (20 seconds per five-day week). Weekly reviews remain player-controlled; fast-test mode remains fast. |
| 22 | Random events should be likely, but not guaranteed, during a project. | **Superseded.** The former 80% gameplay-tuned target was replaced by the source-backed, location- and month-specific NOAA weather proxy described above. |

### Subsequent event-design update

On 2026-12-02, Andrew Rice requested a randomized U.S. location per scenario (shared by both attempts), location-sensitive event rates, and zero or more events with no weekly or per-attempt cap. This supersedes the single-roll and no-valid-target wording in suggestions 5 and 6, and the fixed Judgement Day probability in suggestion 7.

On 2026-12-07, Andrew Rice approved an illustrative four-city NOAA weather frame, source-backed monthly weather-proxy rates, and disabling event types without supportable occurrence and consequence data. The four locations are uniformly sampled but are not nationally representative. A qualifying NOAA weather day delays one in-progress critical outdoor activity by one working day; this remains an explicitly disclosed proxy, not an observed construction shutdown. The earlier 80% gameplay target, material/rework/hazard/catastrophic event models, and player-facing test controls are no longer active. Controlled weather injection and fast-mode validation are isolated on `qa.html`.

### Subsequent screen-scope update

On 2026-12-07, the team decided that relationship arrows, weekend shading on the Gantt chart, cost to date, and the $ and % over-or-under readout are not necessary. They were removed from Outputs.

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
   - **Inputs:** Contract duration 40 working days; baseline finish on working day 35; budget $20,000; base cost $9,000; actual finish at working day 42; crash 2 working days at $300 per day; 2 edits at $250 each; event cost $1,200; general conditions $250 per working day; liquidated damages $400 per late working day.
   - **Expected outputs:** (5-day work weeks, so working days = weekdays.) Attempt cost is $9,000 + $600 crashing + $500 change fees + $1,200 events + (42 × $250) general conditions + (2 × $400) liquidated damages = $22,600. The attempt is 2 working days late to contract, so schedule points = 30. Budget variance = ($20,000 − $22,600) ÷ $20,000 × 100 = −13%; budget points clamp to 0. Attempt score = 30.
   - **Source:** The Cost rules and Scoring sections in this spec; the arithmetic is independently checked by hand.

3. **Seeded event repeatability**
   - **Inputs:** Use the same committed sector and scenario-data fixtures (record their IDs with the test result), game seed 270, and no player edits. Run the same game twice, then compare each project's attempts 1 and 2.
   - **Expected outputs:** Replaying the game seed in the same sector produces the same ordered 3 concept-and-activity-set combinations and locations. Both attempts reuse the selected location and produce the same weather outcome for each shared calendar date. Each daily outcome is a seeded Bernoulli draw using that location and month's qualifying-observation ratio. The weather proxy may produce no qualifying days or multiple days over a project; no target percentage is imposed. A generated day delays one in-progress critical outdoor activity by exactly one working day and adds no event cost; with no eligible activity, it has no schedule effect.
   - **Source:** The monthly ratios and limits are documented in the Random events section and come from the specified NOAA GHCN-Daily observations. The delay effect and daily thresholds are disclosed game-model assumptions, not empirically measured construction stoppages.

4. **Subcontractor conflict penalty and crash lock**
   - **Inputs:** Residential set SFH-01 (fixture values above), no weather delays (game seed 305 gives this set first with none on attempt 1). On the Planning screen, remove the hard C01 to C02 relationship (FS, lag 0) and click Start. Then try to shorten C02.
   - **Expected outputs:** C02 starts on working day 1 (ES = 0). C01 takes 3 working days, so the original rule allowed ES = 3: C02 is 3 working days early and gets 3 + 2 = 5 working days of delay, making its duration 4 + 5 = 9. Shortening C02 is refused. The project finishes on working day 9 (C02) + 4 + 5 + 5 + 6 + 5 + 3 (C03 to C08) = 37. Total cost = $60,000 base + $250 change fee + (37 × $1,000) general conditions = $97,250, with no crash cost, refund, or liquidated damages. Schedule points = 50; budget variance = 2.75%, so budget points = 64; attempt score = 114.
   - **Source:** The Subcontractor conflicts, Cost rules, and Scoring sections in this spec; the arithmetic is independently checked by hand.

### Property checks and edge cases

- For every activity, EF = ES + duration and total float = LS − ES. Forward-pass dates respect all predecessor constraints and the player-set planned start; backward-pass dates use the most restrictive successor constraint.
- LF is never later than the project finish. A (10 working days) to B (2 working days), SS lag 0: the project finishes on working day 10, and A has LF = 10 and total float 0 (B has LF = 10 and total float 8).
- Negative float is critical. A (8 working days, lengthened from 5) to B (8 working days, already started on day 0), FF lag 3: the project finishes on working day 8, and A has LF = 5 and total float −3, so A is critical.
- Check multiple predecessors, multiple successors, tied critical paths, a terminal activity with no successors, positive float, and a planned start later than the logic-driven start.
- Check that schedule and budget points stay between 0 and 100, attempt scores between 0 and 200, and final scores between 0 and 600. Include exact on-time/on-budget scoring (100 points), and inputs that exercise both score caps.
- Check schedule scores: day 35 earns 50 points, day 34 earns 60, day 36 and contract day 40 each earn 50, day 30 reaches the 100-point cap, and one day late at day 41 earns 40. Confirm an exact contract-date and exact-budget attempt totals 100, while the unchanged day-35 baseline no longer receives 75 schedule points.
- Check zero late days produce no liquidated damages, lengthening refunds 50% of the crash rate per working day added, and general conditions use weekdays from start to actual finish.
- Check a finish on a Saturday or Sunday scores as the Friday before it, and weekend days worked are charged the overtime premium.
- Check Planning-screen fees are charged once per net change at Start, and Reset returns to the baseline with $0 in fees.
- Check an added relationship that would create a loop is refused, and nothing changes.
- Check the crash balance rule: crashing one critical working day costs 0.5% to 1.5% of the budget after the general conditions it saves.
- Use the separate QA page to inject a controlled weather event. Confirm it pauses the run, affects at most one in-progress critical outdoor activity by exactly one working day, adds no event cost, and has no schedule effect when no eligible activity is in progress. Confirm unsupported event types are rejected.
- Confirm each game's three selected project locations are deterministic for the game seed and are drawn from the four documented stations. Confirm monthly probabilities equal qualifying observation days divided by valid observation days, and that repeated requests for a location/date return the same weather outcome.
- Across a large seeded sample for each station and month, compare generated weather frequency with the documented monthly ratio using a binomial confidence bound; do not compare against an 80% target or present the proxy as a measured construction delay.
- Across 500 Phoenix scenario seeds over 35 Monday–Friday workdays starting March 1, 2027, confirm the test sample contains both zero-event and multiple-event projects.
- Confirm weather-proxy events can be absent or occur multiple times in one project, are repeatable for shared calendar dates across attempts, and that the same date does not generate duplicate events if the attempt is paused and resumed.
- Once scenario data are written, verify each scenario has 12 to 15 activities, finishes on working day 35 before edits or events, and has exactly 8 critical activities.
- Verify the scenario library has 4 sectors, 4 distinct concepts per sector, and exactly 3 distinct activity-set variants per concept (48 combinations total). Each concept's candidate catalog has more than 15 compatible activities, and each variant contains 12 to 15 distinct activities sampled from that catalog.
- Validate all 48 activity-set fixtures independently: each has a valid relationship graph with no loops, exactly 8 critical activities, a baseline finish on working day 35, a 40-weekday contract, and the required crash balance.
- For a fixed sector and game seed, verify the same 3 ordered concept-and-set combinations are drawn. Confirm no exact combination repeats within a game, while repeated concepts with different sets are allowed. Confirm both attempts reuse the same selected set and that a new game may repeat earlier combinations.

**Resolved in the design review:** an event with no eligible target does nothing that week (#5). **Still open:** the exact seeded event list is deferred until the random-number algorithm is selected.

## Validation results

### Schedule engine (JD Wilson), 2026-12-07

Expected values were worked by hand from this spec before comparing. Days are working days unless marked weekdays; money is US dollars. Engine functions ran in JavaScriptCore; screen and clock checks ran in a temporary single-file copy of the game. JD Wilson then ran the four `qa.html` check buttons (scenario library, weather model, run-time edits, subcontractor conflicts) over a local web server on 2026-12-07, and all passed. Open items are listed in [validation.md](./validation.md).

#### Validation cases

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

#### Property checks and edge cases

| Check | Expected | Actual | Result |
|---|---|---|---|
| CPM equations, 5,000 random FS/SS/FF networks with lags and planned starts | 0 differences from an independent calculation; no LF past finish | 0 differences | Pass |
| LF capped at finish: A (10) to B (2), SS lag 0 | Finish 10; A LF 10, float 0; B LF 10, float 8 days | Same | Pass |
| Negative float is critical: A (lengthened 5 to 8) to started B (8), FF lag 3 | Finish 8; A LF 5, float −3 days, critical | Same (**fixed after the run above**; engine function only) | Pass |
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

#### Simulation clock, normal speed (seed 6, SFH-01)

| Check | Expected | Actual | Result |
|---|---|---|---|
| Time per workday | 4 seconds | 4.00 to 4.02 seconds | Pass |
| Edit made during day 1 | Not charged until the next tick | $0 until day 2, then $250 | Pass |
| Weather event | Clock stops until Continue | Still paused after 9 seconds; next day 4 seconds after Continue | Pass |
| End of week 1 | Pauses until **Continue to next week** | Still paused after 12 seconds | Pass |
| Unworked weekend | Skipped | Fri Mar 5 to Mon Mar 8 in one 4-second tick | Pass |
