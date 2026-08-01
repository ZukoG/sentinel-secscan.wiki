# Sentinel Wiki

Sentinel is a passive web security assessment platform. It scans registered
websites for passive security misconfigurations (HTTPS usage, headers,
SSL/TLS certificate status, HSTS, cookies, redirects), scores the result,
and generates a PDF report. It never performs active attacks, exploitation,
or brute force. Passive assessment only, by design and permanently, not
just for v1.

Built as a combined submission for two university electives: Cybersecurity
(primary) and Cloud Computing (secondary).

## Pages
- [Project Overview](Project-Overview)
- [Architecture](Architecture)
- [Requirements (SRS summary)](Requirements)
- [Build Plan](Build-Plan)
- [Contributing / Workflow](Contributing)

## Current status
- Week 1, Day 1 complete: project scaffolded, [SRS](Requirements) written and merged via [PR #1](https://github.com/ZukoG/sentinel-secscan/pull/1).
- Tracking is set up: 3 [milestones](https://github.com/ZukoG/sentinel-secscan/milestones), issues [#2 to #21](https://github.com/ZukoG/sentinel-secscan/issues) covering the rest of the 21 day build plan.
- Next up: Day 2, core JPA entities and initial schema, tracked in [issue #2](https://github.com/ZukoG/sentinel-secscan/issues/2).

For live, day-to-day progress, check the [Issues](https://github.com/ZukoG/sentinel-secscan/issues) and [Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards rather than this wiki. This wiki covers the parts that don't change every day: what the project is, how it's built, and why.
