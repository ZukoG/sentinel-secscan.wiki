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
- Week 1 complete (Days 1 to 7): project scaffolded and [SRS](Requirements) written (Day 1), core JPA entities and the initial Flyway migration added (Day 2), the dev environment containerized with Docker Compose (Day 3), JWT authentication with BCrypt password hashing added (Day 4), a baseline CI pipeline added and verified green on GitHub Actions (Day 5), website registration/management endpoints added with per-user ownership isolation (Day 6), and the scanner engine skeleton (Strategy pattern) plus its first passive check added and tested (Day 7).
- Week 2 underway: security headers, SSL certificate, and HSTS checks added and tested (Day 8), then cookie security and redirect chain analysis (Day 9), completing the full passive check list from the SRS. All six checks now have real unit test coverage. CI hardened with SAST (CodeQL) and dependency vulnerability scanning (Trivy), both reporting to the Security tab (Day 10).
- The repo's first [Architecture Decision Record](https://github.com/ZukoG/sentinel-secscan/tree/main/docs/adr) landed alongside Day 10, documenting why Trivy was chosen over the plan's originally-named tool, ahead of the batch of ADRs planned for later in the build.
- The scoring engine landed (Day 11): a weighted score and risk rating, resolving the scoring open question flagged in the SRS since Day 1.
- Scan orchestration landed (Day 12): triggering a scan, running it, and persisting the results is now a real, working end-to-end flow, resolving the last open question in the SRS (scans run asynchronously, not blocking the triggering request). Verified against a real site: `example.com` scored 50, risk rating `HIGH`.
- PDF report generation landed (Day 13): `GET /api/scans/{id}/report` returns a real, downloadable PDF for any completed scan, generated fresh from the database on every request rather than stored on disk, see [Architecture](Architecture) for why.
- See the [Architecture](Architecture) page for the data model, infra setup, auth flow, CI, website API, scanner engine, scoring engine, scan orchestration, and report generation as actually implemented, and the [Build Plan](Build-Plan) page for what's done versus what's next.
- Next up: Day 14, historical comparison and a trend endpoint, the last day of Week 2.

For live, day-to-day progress, check the [Issues](https://github.com/ZukoG/sentinel-secscan/issues) and [Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards rather than this wiki. This wiki covers the parts that don't change every day: what the project is, how it's built, and why.
