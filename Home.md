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
- Week 1, Days 1 and 2 complete: project scaffolded, [SRS](Requirements) written, and GitHub tracking (3 milestones, issues [#2 to #21](https://github.com/ZukoG/sentinel-secscan/issues)) set up on Day 1. Core JPA entities and the initial Flyway migration landed on Day 2.
- See the [Architecture](Architecture) page for the data model as actually implemented, and the [Build Plan](Build-Plan) page for what's done versus what's next.
- Next up: Day 3, containerizing the dev environment with Docker Compose.

For live, day-to-day progress, check the [Issues](https://github.com/ZukoG/sentinel-secscan/issues) and [Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards rather than this wiki. This wiki covers the parts that don't change every day: what the project is, how it's built, and why.
