# Verify the schedule engine

*Cleaned export: tool calls, tool output, system messages and private details are removed.*

## Task brief (written by the coordinating agent)

Background (from the session that started this one):
CCE 270 team final project: a browser construction-scheduling game in a single `index.html`, with `qa.html` as the test harness. The user is JD Wilson, who owns the schedule engine (CPM, relationships, lags, crashing, cost rules, subcontractor conflicts, clock) and must validate it. Teammates push to the same public repo; Andrew Rice owns events, scoring and scenario data, Harrison Coy owns screens and look. Float and crash-limit fixes, run-time editing and subcontractor conflicts were all just pushed (through `d281cb4`). Earlier sessions left notes in the project memory folder.

Task:
Follow `AGENTS.md`: read `spec.md`, pull first, add a `prompts.md` entry, rerun the validation cases, then commit and push to `main`.

1. Fix: during a run, the locked Planning screen's cost panel counts weather and conflict delay days as lengthening refunds (see `getPlanningEstimate` and `renderPlanning` in `index.html`). Delay days must never earn a refund. Confirm Running and Results totals are right too.

2. Verify JD's area against the "Validation plan" in `spec.md`: all validation cases, and every property check that touches CPM, relationships, lags, crashing, cost rules, conflicts or the clock (CPM edge cases, loop refusal, planning fees and Reset, lengthening refunds, overtime, general conditions, liquidated damages, weekend finishes, crash balance). Also check the Simulation clock section in normal speed: 4 seconds per workday, weekly pause that waits for the button, event pause, edits applying at the next tick, unworked weekends skipped. Hand-calculate expected values before comparing. Case 3 should cover all three projects, not just the first.

Fix small bugs you find in JD's area; report anything larger, anything in a teammate's area, and any spec contradiction instead of changing it. Do not change cost values (a team decision is pending on 6-day weeks being cheaper than 5-day weeks) or the manual Pause button.

Serving `qa.html` locally has failed or been blocked in earlier sessions. If it is refused, do not work around the block: check what you can another permitted way and list exactly what JD must click.

Done means: a table in your final answer of each check with expected value, actual value and pass/fail; it is also saved to a short `validation.md` in the repo for the team report; changes pushed. Node is not installed on this Mac; `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc` works for running functions. Report anything you could not verify.

Shared notes folder for this group of sessions (outside the repo; read siblings' notes there, leave hand-over notes or large findings there instead of pasting them into messages): [app folder]

## Agent

The engine checks in `jsc` all match my hand values. Now I'm running the QA buttons in a temporary copy of the game in the app's preview, which I'll delete before committing.

I committed and pushed `d95c648`, which fixes the refund bug: weather and conflict delay days no longer earn lengthening refunds. Every check I ran passed, and I'm writing up the results now. The same table is saved in [validation.md](validation.md).

With a lengthened activity, a conflict delay and a weather day in one run, Planning, Running and Results all showed the expected $500 refund and $98,000 total. I added a check for this to `qa.html`; it fails on the old code and passes now.

| Check | Expected | Actual | Result |
|---|---|---|---|
| Case 1: CPM dates | finish working day 9; E float 7 days | same, all dates | Pass |
| Case 2: cost and score | $22,600; 30 points | same | Pass |
| Case 3: seed 270, project 1 (both attempts and replay) | day 44; $108,000; 20 points | same | Pass |
| Case 3: project 2 | day 36; $153,600; 120 points | same | Pass |
| Case 3: project 3 | day 42; $166,400; 60 points | same | Pass |
| Case 4: subcontractor conflict | day 37; $97,250; 114 points | same | Pass |
| CPM edge cases and 5,000 random networks | no differences | no differences | Pass |
| Loop refusal | refused, nothing changes | same | Pass |
| Planning fees and Reset | once per net change; Reset gives $0 | same | Pass |
| Lengthen C01 by 2 days | $2,000 refund; $95,250 | same | Pass |
| Overtime and general conditions, 6-day week | $2,500; $30,000 | same | Pass |
| Liquidated damages, day 40 / day 41 | $0 / $1,000 | same | Pass |
| Saturday and Sunday finishes | score as the Friday before | same | Pass |
| Crash balance, all 48 sets | 0.5–1.5% of budget | 1.0% | Pass |
| Time per workday, normal speed | 4 seconds | 4.00–4.02 seconds | Pass |
| Weekly and event pauses | wait for the button | same | Pass |
| Edits during a run | apply at the next tick | same | Pass |
| Unworked weekends | skipped | Friday to Monday in one tick | Pass |
| `qa.html` edit and conflict checks | 22 of 22; 35 of 35 | same | Pass |

**Not verified:** the app wouldn't let this session set up a local server, so the real `qa.html` never ran over one. I ran the screen checks in a temporary single-file copy, since deleted, and didn't check the layout by eye. To finish, run this in the project folder:

```bash
python3 -m http.server 8765
```

Open `http://localhost:8765/qa.html` and click:
1. **Validate scenario library**
2. **Run weather-model checks**
3. **Run run-time edit checks**
4. **Run subcontractor conflict checks**

Then open `http://localhost:8765/index.html`, start an attempt and look over Planning, Running and Results.

**Found but not changed:**
- **Your area, needs a rule:** if an activity feeding a finish-to-finish link is lengthened after its successor has started, it can show −3 days of float. It then isn't marked critical, so weather can't hit it.
- **Spec contradiction:** the game has a manual Pause button, but the spec says there are no other pauses.
- **Team decision pending:** 6-day and 7-day weeks still come out cheaper than 5-day weeks.
- **Screens:** Running shows no cost to date or amount over or under budget, and the Gantt chart has no relationship arrows or weekend shading. The Results tab also says "Planning estimate only" during a run.
- **Event log:** it shows each event's date, not its week.
