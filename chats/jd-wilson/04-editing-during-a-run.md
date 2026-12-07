# Add editing during a run

*Cleaned export: tool calls, tool output, system messages and private details are removed.*

## Task brief (written by the coordinating agent)

Background (from the session that started this one):
CCE 270 team final project: a browser construction-scheduling game in a single `index.html`, with `qa.html` as the test harness. The user is JD Wilson, who owns the schedule engine (CPM, relationships, lags, crashing, cost rules, subcontractor conflicts, clock). Teammates push to the same public repo; Harrison Coy owns screens and look, so keep UI changes consistent with what exists. Float and crash-limit fixes were just pushed (`025bbbe`, `8bd2042`). Subcontractor conflicts are the next task and depend on this one.

Task:
Follow `AGENTS.md`: read `spec.md`, pull first, add a `prompts.md` entry, rerun the validation cases, then commit and push to `main`.

Task: during a run, only activity duration can be edited today (`queueRunEdit`, `applyPendingRunEdits`, `setPlanningLocked`, `renderRunningActivities` in `index.html`). `spec.md` (Inputs: Player edits; Cost rules; Simulation clock; Screens) also requires these while the clock runs or is paused: relationship type, lag, add and remove a relationship, planned start, and work week (5, 6 or 7 days).

Rules from the spec: each edit takes effect at the next day tick and is charged the $250 change fee when applied, and shows its cost; finished activities cannot be edited; for an in-progress activity only the remaining duration can change; new relationships are soft; loops are refused with a visible message and nothing changes; planned start can never be earlier than logic allows (or earlier than today); the table layout stays fixed while running. Show refusals where the player can see them, as the duration inputs now do.

Work week needs care: `dateAtWorkingDay` and `countWeekendWorkdays` apply one work week to every day from the project start, so a mid-run change would re-date past days. Past days must keep their calendar dates and overtime; the new work week applies only from the next tick. Check every consumer: finish and contract dates, scoring, general conditions, overtime, liquidated damages, weekly pauses, date-keyed weather (`weatherDatesHandled`), and the Gantt. Keep the console-callable functions working with their current inputs.

Do not build subcontractor conflicts or change the manual Pause button. If the spec is silent or contradictory on something, pick the simplest reading and report it rather than rewriting the spec.

Done means: each edit type works in the browser through `qa.html` including its locks and fees; a mid-run work-week change leaves past dates unchanged and charges only weekend days actually worked, with a hand-checked example; spec cases 1 to 3 and all 48 scenario sets still pass; labels use units; changes pushed. Node is not installed on this Mac; use the built-in browser or `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc`. Report anything you could not verify.

Shared notes folder for this group of sessions (outside the repo; read siblings' notes there, leave hand-over notes or large findings there instead of pasting them into messages): [app folder]

## Agent

Still on it: the engine and running-screen code for the new edit types is written. Next I'm checking it over, then testing it in the browser through `qa.html`.

The combined command was blocked, probably because it also created a `.claude/launch.json` server config. I don't need that file, so I'm making only the `qa.html` test changes with the file editor.

`file://` only gives the browser a static snapshot, so the embedded game can't load. I'll copy the two pages to the scratchpad and serve them on this Mac only (127.0.0.1) while I test.

All 20 run-time edit checks pass. Next, the edge cases (calendar switches around weekly and weather pauses, queued-edit interactions) and spec cases 1 to 3.

Spec cases 1 to 3, all 48 sets and the weather check pass. One more guard: with no edits, a run should come out exactly as it did before my change, so I'm comparing against the previous commit.

Identical across all four sectors, weekly pauses included. Now a visual check of the running screen.

Pushed `9728b55` to `main`. While the clock runs or is paused, you can now change relationship type and lag, add or remove relationships, set planned start and switch the work week.

**How edits behave**
- Each edit shows its cost, applies at the next day tick and charges $250 then.
- Queued edits are listed in the side panel and can be cancelled.
- Refusals (loops, locked work, out-of-range values) appear beside the control.
- A work-week change leaves past dates and overtime as they were.

**Hand-checked work-week example:** 5-day weeks through working day 7 (Tue, Mar 9, 2027), then 6-day weeks:

| Result | Value |
|---|---|
| Finish (working day 35) | Sat, Apr 10 |
| Saturdays charged | 5 ($2,500 overtime) |
| Weekdays of general conditions | 30 ($30,000) |
| Total cost | $92,750 |
| Attempt score | 186 points |

**Tests:** the 20 new run-time edit checks in `qa.html`, spec cases 1–3, all 48 scenario sets and the weather check pass. With no edits, seed 270 runs in all four sectors match the previous version.

**Choices where the spec is silent** (also logged in `prompts.md`):
- A relationship locks once its successor has started.
- A new edit to the same item replaces the queued one; re-entering the current value cancels it.
- Each calendar week gets one review, even if you add weekend days after it.
- A day already paused for weather keeps the old work week.

**Also changed:** the Gantt contract marker now moves with the work week (it stayed at day 40 on 6- and 7-day weeks), the running screen shows weekend days worked, and `README.md` mentions run-time editing.

**Not verified:** I drove the controls by script and checked one screenshot, not by hand with a mouse or on GitHub Pages.

**Noticed, not fixed**
- On the Planning screen, you can't move a planned start earlier without clearing it first.
- The running screen's contract date is hard-coded.
- The Gantt has no weekend shading or relationship arrows, which the spec asks for (Harrison's area).

I left hand-over notes for the subcontractor-conflicts task in the shared notes folder.

## JD Wilson

Fix the Planning screen so planned starts can move earlier

## Agent

The fix is committed and pushed (`6d588a6`); I'm just wrapping up.

I pushed `6d588a6`: on the Planning screen, you can now move a planned start earlier without clearing it first, down to the earliest working day logic allows.

The limits had counted the activity's own planned start as part of its logic, so the minimum rose each time you pushed it later. The Planning screen now uses the same calculation as the running screen.

I added two checks to `qa.html` (moving earlier works; going before logic is refused). All 22 checks, spec cases 1–3 and the 48 scenario sets pass. I tested by script, not by hand with a mouse.
