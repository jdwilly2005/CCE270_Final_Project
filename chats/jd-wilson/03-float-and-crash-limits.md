# Fix float and crash limits

*Cleaned export: tool calls, tool output, system messages and private details are removed.*

## Task brief (written by the coordinating agent)

Background (from the session that started this one):
CCE 270 team final project: a browser construction-scheduling game in a single `index.html`, with `qa.html` as the test harness. The user is JD Wilson, who owns the schedule engine (CPM, relationships, lags, crashing, cost rules, subcontractor conflicts, clock). Teammates push to the same public repo. JD approved this fix, including the one-line `spec.md` correction. Other engine gaps (run-time editing, subcontractor conflicts, manual Pause button) are separate later tasks and are out of scope here.

Task:
Follow `AGENTS.md`: read `spec.md`, pull first, add a `prompts.md` entry, rerun the validation cases, then commit and push to `main`.

Fix two bugs:

1. Total float. In `calculateCPM` in `index.html`, LF for an activity with successors is the minimum of the successor constraints only, so it can exceed the project finish. Example: A (10 days) SS lag 0 to B (2 days) finishes on day 10 but A shows LF 18 and total float 8; it should show LF 10 and float 0. Cap LF at the project finish. Make the matching correction to step 3 (Backward pass) of the Schedule engine section in `spec.md`, and add this example to the validation plan's property checks.

2. Crash limit. In `queueRunEdit` in `index.html`, an in-progress activity accepts any remaining duration of 1 or more, so elapsed + remaining can fall below `minimumDuration`. The total duration must never go below `minimumDuration` (remaining must still be at least 1). Check that `applyPendingRunEdits` cannot break the limit either, since time passes between queueing and applying an edit, and that the run table's input limits match.

Done means: both fixed; spec validation case 1 (finish day 9; E has float 7, A to D critical) and case 2 ($22,600 total cost, 30 schedule points, 0 budget points) still match; the scenario-library validator still passes for all 48 sets; the crash limit is checked in the browser through `qa.html`; changes pushed. Node is not installed on this Mac; use the built-in browser or `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc`. Report anything you could not verify.

Shared notes folder for this group of sessions (outside the repo; read siblings' notes there, leave hand-over notes or large findings there instead of pasting them into messages): [app folder]

## Agent

That command removed nothing; the safety check couldn't parse its inline script. I'll save the script as a file and run it with a plain command.

Both bugs are fixed, committed as `025bbbe` and pushed to `main`.

- **Total float:** LF is now capped at the project finish. Your example shows A with LF 10 and float 0. I made the matching change to step 3 in `spec.md` and added the example to the property checks.
- **Crash limit:** the run table, `queueRunEdit` and `applyPendingRunEdits` now share one limit, so total duration can't drop below the minimum and remaining stays at least 1 working day. An edit that is out of limits when applied is skipped, logged and not charged.

**Checks that passed**
- **Spec case 1:** finish day 9, E float 7, A to D critical.
- **Spec case 2:** $22,600 total cost, 30 schedule points, 0 budget points.
- **Spec case 3:** with seed 270, both attempts and a replay matched.
- **Library and weather:** all 48 sets and the QA weather-rate check passed.
- **Crash limit in `qa.html`:** values below the limit were refused and the limit itself was accepted.

**Limits of what I verified**
- The apply-time guard can't be triggered through the screen, because queued edits apply before the clock advances. I tested it by calling the function directly.
- Case 3 played only the first of the three drawn projects.
- I didn't rerun the rest of the property checks.

**Follow-up, not fixed:** when a run-time edit is refused, the "Duration must be between…" message is immediately overwritten by the screen refresh. The player only sees the value snap back.

I served the pages from a temporary local server, which is now stopped.

## JD Wilson

fix the refused-edit message so players can see it

## Agent

The refused-edit message is now visible. Under the activity's input, players see "Not changed. Enter a whole number from X to Y working days."

The message stays through clock ticks, and the range updates as days pass. It clears when a valid edit is queued, moves if a different activity's edit is refused, and resets with a new attempt.

I checked it through `qa.html` and reran spec cases 1–3 (case 3 on the first project only) and the 48-set validator, all passing. It's committed as `8bd2042` and pushed to `main`, with the `prompts.md` entry.
