# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The full project briefing lives next to the app and is imported here so it loads from the repo root:

@CityCreekHub/CLAUDE.md

## Repo layout

- `CityCreekHub/City_Creek_Estimating_Hub.html` is the entire app. Everything else is reference material, not code.
- `CityCreekHub/CostHistory_Module_Spec.md` is the spec (v2) for the planned Cost History / Budget Builder module. Read it before working on that module.
  - Phase 0 is backfilling the 53 blank `projectType` values.
  - Don't rebuild the taxonomy or the bid import.
- `CityCreekHub/Trade Partner Commitment History/` holds the source commitment PDFs, split into `1.Finished Jobs` and `2.Active Jobs`.
- `CityCreekHub/Versions.Backup/` holds JSON exports of the user's data. Use them for testing imports and restores; never overwrite them.
- `CityCreekHub/CCCOverhead.docx` is a business reference document, not app input.

## Commands

There is no package manager, build, lint or committed test script. Open the HTML file directly in a browser. To verify a change, follow the Playwright approach in the briefing's Testing section: load over `file://`, render every view in light and dark, and fail on any `pageerror` or a missing `#main h1`.

## Extra rules not in the briefing

- Never import RSMeans line items. They're licensed content.
- Never fabricate costs or factors. Mark estimated values as estimates.

## Pending work on another branch

`origin/claude/adoring-brahmagupta-5n7az0` has a one-line fix that isn't on `main`: "Guard scorecard against a year with no bid data". It makes `computeYearStats` default counts to 0 for years like 2027. Check whether it has landed before touching that function.
