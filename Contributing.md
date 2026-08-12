# Contributing / Workflow

## Branching and PRs
- Feature branches, then a pull request into `main`. Nothing gets pushed straight to `main`.
- Every issue gets opened before the work starts, and referenced in the commit (`Closes #N` or `Refs #N`).
- This applies even to small, incidental fixes found while working on something else, not just the planned day-by-day items. See issue #23 for an example: a one-line config fix still got its own issue and PR rather than being folded silently into other work.

## Commit style
Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `test:`.

## Commit granularity
As of Day 12: commit each file (or a small, tightly related group, like a
DTO and the entity it maps) separately as it's finished, rather than
bundling a whole day's work into one commit at the end. Day 12 landed as
11 separate commits on one PR. Earlier days (1 through 11) bundled each
day into a single commit instead, that was a deliberate earlier choice,
not an inconsistency to fix retroactively.

## Labels
- `type: feat` / `type: fix` / `type: docs` / `type: chore` / `type: ci` / `type: test`, matching the commit prefix.
- `elective: cyber` / `elective: cloud` / `elective: both`, marking which elective the work primarily proves.

## Milestones
One per week: Week 1 - Foundation, Week 2 - Core Scanner & Reporting, Week 3 - Cloud & Demo. Every issue belongs to one.

## PR descriptions
Keep them substantive: what changed, why, how it was tested. That write-up doubles as interview prep later.

## Architecture Decision Records
When a real technical decision gets made, especially one that deviates
from an existing plan or picks between genuinely competing options, it
gets written up in [`docs/adr/`](https://github.com/ZukoG/sentinel-secscan/tree/main/docs/adr),
sequentially numbered, close to when the decision actually happened
rather than batched at the end. A PR description or commit message
explains *what* changed; an ADR explains *why*, for anyone reading the
repo later without the surrounding conversation. See
[`0001`](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/adr/0001-dependency-scanning-trivy-over-owasp-dependency-check.md)
for the shape: Context, Decision, Alternatives considered, Consequences.
