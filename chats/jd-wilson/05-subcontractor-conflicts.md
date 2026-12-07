# Build subcontractor conflicts

*Cleaned export: tool calls, tool output, system messages and private details are removed.*

## Task brief (written by the coordinating agent)

Background (from the session that started this one):
CCE 270 team final project: a browser construction-scheduling game in a single `index.html`, with `qa.html` as the test harness. The user is JD Wilson, who owns the schedule engine (CPM, relationships, lags, crashing, cost rules, subcontractor conflicts, clock). Teammates push to the same public repo; Harrison Coy owns screens and look. Run-time editing of relationships, lag, planned start and work week was just added (`9728b55`, `6d588a6`); a relationship locks once its successor has started. The editing session left hand-over notes for this task in the project memory folder.

Task:
Follow `AGENTS.md`: read `spec.md`, pull first, add a `prompts.md` entry, rerun the validation cases, then commit and push to `main`.

Task: build the "Subcontractor conflicts" section of `spec.md` in `index.html`; none of it exists yet. A conflict happens when the player weakens a hard relationship (changes its type, cuts its lag, or removes it) and the successor actually starts earlier than the original type and lag allow, measured against the predecessor's current actual dates. Crashing a predecessor legitimately lets the successor start sooner with no penalty. The penalty is a delay added to the successor equal to the working days it started too early plus 2 working days. The conflict delay is locked: that activity cannot be crashed afterward. Soft relationships carry no penalty.

Cover weakening done on the Planning screen as well as during a run, restoring the original rule before the successor starts (no penalty), several hard predecessors on one successor, FF and SS originals, one penalty per activity start, and a fresh state on attempt 2. Tell the player what happened and why, with units, and record it in the event log. Do not add a new pause (the spec allows only weekly and event pauses) and do not change the manual Pause button. Do not change overtime or other cost values. Where the spec is silent, pick the simplest reading and report it rather than rewriting the spec; if you think a validation case for conflicts belongs in `spec.md`, add it with a hand calculation.

Done means: the cases above are checked in `qa.html`; the penalty and crash lock have a hand-checked example; spec cases 1 to 3, all 48 scenario sets and the existing `qa.html` checks still pass; changes pushed. Node is not installed on this Mac; use the built-in browser or `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc`. Report anything you could not verify.

Shared notes folder for this group of sessions (outside the repo; read siblings' notes there, leave hand-over notes or large findings there instead of pasting them into messages): [app folder]

## Agent

Reading is done. The conflict check will compare each activity, at the moment it starts, against the original hard links, and I'm checking the fixtures and markup before writing it.

Writing the temporary server config was blocked, so I'll leave that alone and see whether the QA page runs from the file preview without a server.

Scripts can't reach scratchpad pages, so I'll put the throwaway copy in the project folder just long enough to run it, then delete it.

All 33 conflict checks pass, but that seed's run had 4 weather days, so the exact $97,250 and 114 points weren't exercised end to end. I'll find a dry seed and pin the check to it.

Seed 305 runs dry and ends exactly on the hand calculation: day 37, $97,250, 114 points. Now I'll pin the QA check to it and add the case to the spec.

Pushed as `d281cb4`. I'm leaving a short note for the other sessions, then reporting.

I built subcontractor conflicts and pushed them to `main` (`d281cb4`).

**How it works:** when an activity starts, any hard link you changed or removed is checked against its original type and lag. Starting early adds the days early + 2 working days to the activity and locks it against crashing. A notice and an event-log entry explain why, and the clock doesn't pause.

**Hand-checked example (now case 4 in `spec.md`):** in set SFH-01, remove C01 → C02. C02 starts 3 days early, gets 5 days of delay and can't be shortened. The project finishes on working day 37 at $97,250 for 114 points, and the game matched this exactly.

**One other change:** Planning now stays locked after a finished attempt until Try Again or Next Project. Before, clicking Start there began attempt 2 with attempt 1's delays.

**Choices where the spec is silent:**
- The delay lengthens the successor, and is decided once, when it starts.
- A predecessor that hasn't started is measured by its forecast dates.
- Several broken rules on one activity give one penalty, from the worst one.
- A locked activity can still be lengthened (up to normal + 5 days), but not shortened.
- Re-adding an original hard link keeps it hard rather than soft.

**Tests:** 34 new conflict checks, the 22 existing edit checks, spec cases 1–3, all 48 sets and the weather check passed.

**Not verified:**
- **Real `qa.html`:** auto mode blocked the local server setup, so the checks ran in a temporary single-file copy that I deleted afterward. Open `qa.html` over a web server once and click the check buttons.
- **SS, FF and multiple hard predecessors:** every built-in link is FS with no lag, so these were tested by calling the conflict function directly, not through play.

**Follow-ups, not fixed:**
- The locked Planning screen's cost panel counts weather and conflict days as lengthening refunds during a run; Running and Results totals are unaffected by this.
- How to Play doesn't mention conflicts yet (Harrison's area).
