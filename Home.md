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
- Week 1, Days 1 to 4 complete: project scaffolded and [SRS](Requirements) written (Day 1), core JPA entities and the initial Flyway migration added (Day 2), the dev environment containerized with Docker Compose (Day 3), and JWT authentication with BCrypt password hashing added (Day 4). All verified end to end against a real Postgres via `docker compose up --build`, no mocks: register, login, and a protected endpoint all behave correctly.
- See the [Architecture](Architecture) page for the data model, infra setup, and auth flow as actually implemented, and the [Build Plan](Build-Plan) page for what's done versus what's next.
- Next up: Day 5, a basic CI pipeline.

For live, day-to-day progress, check the [Issues](https://github.com/ZukoG/sentinel-secscan/issues) and [Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards rather than this wiki. This wiki covers the parts that don't change every day: what the project is, how it's built, and why.
