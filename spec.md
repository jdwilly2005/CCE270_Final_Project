# Spec: Construction Schedule Game (working title)

## Purpose

A browser game that teaches construction scheduling. The player manages a CPM schedule of 12 to 15 activities on an 8-week (40-working-day) project, reacts to random problems like weather and late materials, and tries to finish on or before the contract date and under the contract budget.

- The player learns how relationships (FS, SS, FF), lags, the critical path, and crashing affect the finish date and the cost.
- The player plays 3 scenarios, gets 2 attempts at each, and the final score is the sum of the best attempt in each scenario.

## Users

- **Who:** Construction management and civil engineering students (for example, CCE 270 classmates), plus early-career project engineers and assistant superintendents.
- **What they already know:** The basic order of construction work (sitework, foundations, framing, finishes), how to read a Gantt chart, and what a budget and a deadline are.
- **What they may not know yet:** Start-to-Start and Finish-to-Finish relationships, lags, total float, and the cost of crashing. The game's instructions screen explains these terms in one or two sentences each.
- **Where they play:** On a laptop or desktop browser. No install, no account.

## Inputs

**Scenario data (built into the game, one set per scenario):**
- Project name and description
- Contract duration: 40 working days (8 weeks at 5 working days per week)
- Contract budget ($)
- General conditions cost ($ per working day): site overhead that accrues every day the project is open
- Liquidated damages ($ per working day late)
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
- Activity planned start (working day). An activity can be pushed later within its float, but never earlier than its logic allows.
- Which locks during the run: finished activities can't be edited. For an in-progress activity, only its remaining duration can be changed.

## Calculations

### Schedule engine (CPM)

Working days only. The project starts at day 0. An activity with ES = 0 and a duration of 5 is shown to the player as "Day 1 to Day 5".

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
6. **Scenario rule:** at the start of each scenario (normal durations, no events), exactly 8 activities are critical, and the project finishes on day 40.

### Cost rules

- **Crashing:** shortening an activity costs its crash rate × working days shortened.
- **Change fee:** every edit (duration, relationship, lag, or start) costs a flat $250 (proposed). This represents coordination with subs and follows the team plan that every adjustment costs money.
- **Lengthening** a duration costs only the change fee. Base cost is not refunded.
- **General conditions:** $ per working day × actual project duration (working days).
- **Liquidated damages:** $ per working day × working days past the contract date.
- **Total cost** = sum of base costs + crash costs + change fees + event costs + general conditions + liquidated damages.
- **Starting budget rule:** each scenario's contract budget is set so that the cost of the original schedule with no events and no edits is 95% of the budget. That leaves 5% contingency.

### Subcontractor conflicts

- A conflict happens when the player weakens a **hard** relationship and the successor actually starts earlier than the original hard logic allowed. Weakening means changing its type, cutting its lag, or removing it.
- The penalty is a delay added to the successor that equals the number of working days it started too early plus 2 working days (proposed).
- Conflict delay is locked. That activity can't be crashed afterward, so the time can't be made up.
- Soft relationships can be changed with no conflict penalty, only the change fee.

### Simulation clock

- 1 working day = 2 real seconds (proposed). 8 weeks then take about 80 seconds plus pauses.
- **Weekly pause:** after each week (every 5 working days), the clock pauses and a 15-second countdown asks "Any changes?" The player can edit during the countdown. The run resumes automatically at 0, or right away if the player clicks Resume.
- **Event pause:** an unforeseen event stops the clock until the player clicks Continue. The player can edit first.
- The player can also edit while the clock runs. There are no other pauses.

### Random events

At most one event per week (proposed). Events come from a **seeded** random number generator, so a given scenario + attempt + seed always gives the same events. That makes testing repeatable.

| Event | Chance per week (proposed) | Effect (proposed) |
|---|---|---|
| Weather delay | 25% | +1 to 3 working days to one in-progress outdoor activity |
| Material lead time | 15% | One unstarted activity can't start for 3 to 7 working days |
| Trade damage / rework | 10% | +2 to 4 working days to one in-progress or just-finished activity, and +$1,000 to $5,000 |
| Act of God | 3% | +5 working days to every in-progress activity, and +$10,000 |
| Judgement Day | 0.5% | The attempt ends immediately with 0 points |

Event delays are added to the affected activity's duration, and the CPM recalculates. The player can then crash or re-sequence to recover.

### Scoring

For each attempt:
- **Days early** E = contract duration − actual finish (working days). Negative means late.
- **Schedule points** = 50 + 5 × E, kept between 0 and 100.
- **Budget variance** V = (budget − total cost) ÷ budget × 100 (percent). Negative means over budget.
- **Budget points** = 50 + 5 × V, kept between 0 and 100 and rounded to the nearest whole point.
- **Attempt score** = schedule points + budget points (0 to 200). Finishing exactly on time and exactly on budget scores 100.
- **Scenario score** = the better of the player's 2 attempts.
- **Final score** = sum of the 3 scenario scores (0 to 600).

### Scenarios

Three scenarios of increasing difficulty, each 12 to 15 activities and 40 working days. Activity data (durations, costs, logic) is still to be written and checked so that each one has exactly 8 critical activities. Starter ideas:

1. **Retail tenant improvement** (easiest): demo, framing, MEP rough-in, inspections, drywall, ceilings, finishes, flooring, fixtures, punch list
2. **Single-story CMU storage building:** site prep, footings, slab, CMU walls, roof joists, roofing, doors, electrical, paving, punch list
3. **Parking lot and site utilities** (hardest, mostly outdoor so more weather risk): survey, erosion control, excavation, storm drain, water line, base course, curb and gutter, paving, striping, landscaping

## Outputs

- Gantt chart: one bar per activity, critical activities in red, float shown as a thin line after non-critical bars, relationship arrows, a "today" line during the run, and the contract date marked.
- Project finish: forecast and actual (working day and calendar date) vs. the contract date, with days early or late.
- Cost: cost to date and forecast total cost ($) vs. the contract budget, with $ and % over or under.
- Cost breakdown: base, crashing, change fees, events, general conditions, liquidated damages ($).
- Event log: each event with its week, what it hit, and its time (working days) and cost ($) impact.
- Scores: schedule points, budget points, attempt score, best scenario score, and final score (out of 600).

## Screens

Look: simple and clean, more polished than ThatPMGame. That means flat modern colors, plenty of white space, a readable sans-serif font, and red for critical work only. No cluttered borders or bright yellow banners.

1. **Home:** game title, Play, How to Play, and the 3 scenario cards with each one's best score so far.
2. **How to Play:** short explanation of the goal, FS/SS/FF, lag, float, crashing, the events, and scoring.
3. **Planning (before the run):** scenario name, contract date, and budget on top. Gantt chart in the middle. Below it an activity table with editable duration, relationship, lag, and planned start, with each change's cost shown before it's applied. A cost panel and a **Start** button.
4. **Running:** the same layout with a day counter and a moving today line. Edits are still allowed. Two pop-ups:
   - Weekly pop-up: "Week N done. Any changes?" with a 15-second countdown and a Resume button
   - Event pop-up: what happened and its impact, with a Continue button
5. **Results (after each attempt):** finish vs. contract, cost vs. budget with the breakdown, points, and the event log. Buttons: **Try Again** (if attempt 2 is left) or **Next Scenario**.
6. **Final Score:** the three scenario scores and the total out of 600, plus Play Again.

## Platform and structure

- **Web app:** a single `index.html` (HTML, CSS, and JavaScript in one file) hosted on GitHub Pages. No server, no login.
- Scenario data is stored as JavaScript objects inside `index.html`.
- Best scores are saved in the browser's localStorage, so they're lost if the player clears their browser data.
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
- Holidays and weekend work (5-day work weeks only)
- Saving and resuming a scenario partway through
- Phone layouts (laptop and desktop browsers only)
- Sound and music
- Player-made custom scenarios

## Team workflow

| Area | Owner |
|---|---|
| Schedule engine: CPM math, relationships, lags, crashing, cost rules, subcontractor conflicts, clock | JD Wilson |
| Random events, scoring, scenario data (3 scenarios) | Andrew Rice |
| Screens, Gantt chart drawing, look and feel, How to Play text | Harrison Coy |
| Validation cases and results | Everyone: each owner validates their own area |
| README, screenshots, contribution report | Everyone |

- Pull before starting. Say in the group chat what you're working on. Push after every change that passes validation.
- Only one person edits `spec.md` at a time. Pull first, and push as soon as you're done.

## Design review

*To be added in Part 1, Step 4: run the agent's design review, then list each suggestion and what the team decided.*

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
   - **Expected outputs:** Baseline cost is $9,000 + (40 × $250) = $19,000, or 95% of the budget. Attempt cost is $9,000 + $600 crashing + $500 change fees + $1,200 events + (42 × $250) general conditions + (2 × $400) liquidated damages = $22,600. The attempt is 2 working days late, so schedule points = 40. Budget variance = ($20,000 − $22,600) ÷ $20,000 × 100 = −13%; budget points clamp to 0. Attempt score = 40.
   - **Source:** The Cost rules and Scoring sections in this spec; the arithmetic is independently checked by hand.

3. **Seeded event repeatability**
   - **Inputs:** Use the same committed scenario-data fixture (record its ID with the test result), attempt 1, and seed 270. Run it twice with identical inputs and no player edits.
   - **Expected outputs:** Both runs produce identical ordered event records, including each event's week, target, time impact, and cost impact. Each run has at most one event per week, and every event's target and impact obey the Random events rules. Do not require a particular event list until the random-number algorithm is specified.
   - **Source:** The Random events section in this spec, which requires the same scenario, attempt, and seed to reproduce the same events.

### Property checks and edge cases

- For every activity, EF = ES + duration and total float = LS − ES. Forward-pass dates respect all predecessor constraints and the player-set planned start; backward-pass dates use the most restrictive successor constraint.
- Check multiple predecessors, multiple successors, tied critical paths, a terminal activity with no successors, positive float, and a planned start later than the logic-driven start.
- Check that schedule and budget points stay between 0 and 100, attempt scores between 0 and 200, and final scores between 0 and 600. Include exact on-time/on-budget scoring (100 points), and inputs that exercise both score caps.
- Check zero late days produce no liquidated damages, lengthening does not refund base cost, and general conditions use actual project duration.
- Exercise each event type with a controlled test draw, including its eligible target and allowed time/cost range. Confirm Judgement Day ends the attempt with 0 points.
- Do not expect short test runs to match the event chance percentages exactly; a statistical frequency test needs a defined sample size and tolerance.
- Once scenario data are written, verify each scenario has 12 to 15 activities, finishes on working day 40 before edits or events, and has exactly 8 critical activities.

**Open decision:** Define what happens when an event has no eligible target (for example, a weather delay when no outdoor activity is in progress). The exact seeded event list is also deferred until the random-number algorithm is selected.
