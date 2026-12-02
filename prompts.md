# Prompt Log

## 2026-11-30 — Repository setup

**Who:** JD Wilson

**What they asked:** Set up the shared GitHub repo for the CCE 270 team final project: check that git and the GitHub CLI are installed and signed in, create the `CCE270_Final_Project` folder, add AGENTS.md (team rules for every teammate's AI agent), CLAUDE.md (points to AGENTS.md) and this prompts.md log, initialize Git, publish to GitHub as a public repo, and invite teammates andrewcrice21 and kickcoy1 with write access.

**What changed:**
- Checked tools: git was installed and `user.name`/`user.email` were set. The GitHub CLI was missing, so JD installed gh 2.106.0 and signed in as jdwilly2005.
- Created the folder `CCE 270/CCE270_Final_Project`.
- Added AGENTS.md, CLAUDE.md and prompts.md.
- Initialized Git on branch `main`, committed the three files, and published the public repo https://github.com/jdwilly2005/CCE270_Final_Project.
- After JD approved, invited andrewcrice21 (Andrew Rice) and kickcoy1 (Harrison Coy) as collaborators with write access.
- spec.md does not exist yet, so there were no validation cases to run.

**Did it work:** Yes. The repo is public on GitHub with all files pushed. Both invites were sent and are pending until each teammate accepts.

## 2026-11-30 — Draft spec.md from the team's plan

**Who:** JD Wilson

**What they asked:** Draft spec.md from the team's plain-English plan (a construction schedule game), following the spec guide in Part 1: Design, and clarify anything unclear.

**What changed:**
- spec.md did not exist yet, so this request creates it.
- Asked JD four questions. Answers: web app; full draft, with each teammate committing their own part; use the proposed owner split (JD = schedule engine, Andrew = events/scoring/scenarios, Harrison = screens/UI); graded-points scoring.
- Wrote the full team draft outside the repo (`Final Project/Project 3 Planning/spec_full_draft.md`) so each teammate can copy in their own sections.
- Created spec.md with JD's sections: Purpose, Inputs, Calculations (schedule engine, cost rules, subcontractor conflicts, simulation clock), Platform and structure, Team workflow. Andrew's and Harrison's sections are placeholders for them to fill and commit. Design review and Validation plan are placeholders for Part 1 Steps 4 and 5.
- No code exists yet, so there were no validation cases to run.

**Did it work:** Yes. The spec draft is written. Open questions for the team (game speed, fees, event odds, same events on attempt 2, meaning of "start date", negative lags, TA approval) are listed at the end of the full draft.

## 2026-11-30 — Add Harrison Coy's spec.md sections

**Who:** Harrison Coy

**What they asked:** Pull the latest changes from GitHub, replace the existing Harrison Coy placeholders in `spec.md` under Users, Screens, and Out of scope with the supplied section text without changing other sections, add this prompt-log entry, commit with the requested message, and push to GitHub.

**What changed:**
- Replaced the three existing placeholders with the supplied Users, Screens, and Out of scope content while keeping the existing headings.
- Added this prompt-log entry.
- Pulled from `origin/main`; it was already up to date. `git diff --check` passed, and no concrete validation cases are currently defined in `spec.md`.

**Did it work:** Yes. The supplied content is in place, existing headings were preserved, and the scoped diff passed validation. No concrete validation cases are currently defined in `spec.md`.

## 2026-12-02 — Add Andrew Rice's spec.md sections

**Who:** Andrew Rice

**What they asked:** Pull the latest changes from GitHub, replace each Andrew Rice placeholder in `spec.md` with the supplied sections under the existing headings, add this prompt-log entry, commit with the requested message, and push to GitHub.

**What changed:**
- Replaced the placeholders under Random events, Scoring, Scenarios, and Outputs with the supplied text, keeping the existing headings and all other sections unchanged.
- Added this prompt-log entry.
- Pulled from `origin/main`; it was already up to date. `git diff --check` passed, and no concrete validation cases are currently defined in `spec.md`.

**Did it work:** Yes. The supplied sections are in place, existing headings were preserved, and the scoped diff passed validation. No concrete validation cases are currently defined in `spec.md`.

## 2026-12-02 — Check spec.md and run the design review

**Who:** JD Wilson

**What they asked:** Check spec.md on GitHub for what's still missing, then start the design review (Part 1, Step 4).

**What changed:**
- Pulled. spec.md now has every teammate's sections (commits from JD Wilson, Harrison Coy, and Andrew Rice). Still missing: the Design review and Validation plan sections, plus the scenario numbers (durations, costs, and logic for each scenario).
- Reviewed the design without writing code. Wrote 17 suggestions in 4 groups (gaps and contradictions, game balance, validation, minor) to `Final Project/Project 3 Planning/design_review_suggestions.md`, outside the repo, for the team to decide on. spec.md was not changed. The Design review section is added after the team decides.
- No code exists yet, so there were no validation cases to run.

**Did it work:** Yes. The review is ready for the team's decisions.

## 2026-12-02 — Set up the validation plan

**Who:** Andrew Rice

**What they asked:** Pull the latest changes from GitHub and help work through a validation plan for `spec.md`.

**What changed:**
- Added three validation cases for mixed-relationship CPM calculations, hand-checked cost and scoring, and same-seed event repeatability.
- Added property checks, edge cases, and open decisions. Cited the U.S. GAO *Schedule Assessment Guide* as the public CPM reference.
- Kept a fixed seeded-event list deferred, as requested, until the random-number algorithm is chosen.
- Pulled from `origin/main`; it was already up to date. The CPM and cost/score expected values were independently hand-calculated.

**Did it work:** The draft plan is in `spec.md`; formatting checks passed, and the CPM and cost/score examples were checked by hand, with the cost/score arithmetic also verified independently. The event behavior for weeks with no eligible target remains an open decision.
