# Contributing / Workflow

## Branching and PRs
- Feature branches, then a pull request into `main`. Nothing gets pushed straight to `main`.
- Every issue gets opened before the work starts, and referenced in the commit (`Closes #N` or `Refs #N`).

## Commit style
Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `test:`.

## Labels
- `type: feat` / `type: fix` / `type: docs` / `type: chore` / `type: ci` / `type: test`, matching the commit prefix.
- `elective: cyber` / `elective: cloud` / `elective: both`, marking which elective the work primarily proves.

## Milestones
One per week: Week 1 - Foundation, Week 2 - Core Scanner & Reporting, Week 3 - Cloud & Demo. Every issue belongs to one.

## PR descriptions
Keep them substantive: what changed, why, how it was tested. That write-up doubles as interview prep later.
