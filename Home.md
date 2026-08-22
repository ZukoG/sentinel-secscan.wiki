# Sentinel Wiki

Sentinel is a passive web security assessment platform. It scans registered
websites for passive security misconfigurations (HTTPS usage, headers,
SSL/TLS certificate status, HSTS, cookies, redirects), scores the result,
and generates a PDF report. It never performs active attacks, exploitation,
or brute force. Passive assessment only, by design and permanently, not
just for v1.

Built as a combined submission for two university electives: Cybersecurity
(primary) and Cloud Computing (secondary).
[**v1.0.0**](https://github.com/ZukoG/sentinel-secscan/releases/tag/v1.0.0)
is tagged and released.

## Pages
- [Project Overview](Project-Overview)
- [Architecture](Architecture)
- [Requirements (SRS summary)](Requirements)
- [Build Plan](Build-Plan)
- [Contributing / Workflow](Contributing)

## Current status
- Week 1 complete (Days 1 to 7): project scaffolded and [SRS](Requirements) written (Day 1), core JPA entities and the initial Flyway migration added (Day 2), the dev environment containerized with Docker Compose (Day 3), JWT authentication with BCrypt password hashing added (Day 4), a baseline CI pipeline added and verified green on GitHub Actions (Day 5), website registration/management endpoints added with per-user ownership isolation (Day 6), and the scanner engine skeleton (Strategy pattern) plus its first passive check added and tested (Day 7).
- Week 2 complete (Days 8 to 14): security headers, SSL certificate, and HSTS checks added and tested (Day 8), then cookie security and redirect chain analysis (Day 9), completing the full passive check list from the SRS with real unit test coverage on all six checks. CI hardened with SAST (CodeQL) and dependency vulnerability scanning (Trivy), both reporting to the Security tab, alongside the repo's first [Architecture Decision Record](https://github.com/ZukoG/sentinel-secscan/tree/main/docs/adr) (Day 10). The scoring engine landed (Day 11), resolving the scoring open question flagged in the SRS since Day 1. Scan orchestration landed (Day 12): triggering a scan, running it asynchronously, and persisting the results is a real, working end-to-end flow, resolving the SRS's last open question. PDF report generation landed (Day 13), a real downloadable PDF for any completed scan, generated fresh on every request rather than stored on disk. History and trend endpoints landed (Day 14), closing out FR-5.3 and the whole week.
- Week 3 complete (Days 15 to 20): the [STRIDE threat model](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/THREAT_MODEL.md) landed (Day 15), walking all six STRIDE categories against the real architecture and surfacing one new finding, an unmitigated SSRF-adjacent gap in the scanner engine. Three more [Architecture Decision Records](https://github.com/ZukoG/sentinel-secscan/tree/main/docs/adr) landed (Day 16), covering PostgreSQL, JWT over sessions, and the Strategy pattern, continuing the numbering `0001` already started. A generated OpenAPI spec and Swagger UI landed (Day 17), served straight from the real controllers, verified to accurately reflect which endpoints actually require a JWT rather than just assumed correct. Baseline, documentation-grade Terraform and Kubernetes manifests landed (Day 18), proving IaC/orchestration understanding without needing a live AWS account or cluster, stated plainly rather than left implied. A deployment guide, cloud architecture doc, and monitoring plan landed (Day 19), alongside a full end-to-end smoke test on a clean checkout, register through report download, all still working after 19 days of changes. A roadmap, a fully rewritten [README](https://github.com/ZukoG/sentinel-secscan/blob/main/README.md), and a demo script closed out the week (Day 20), and [v1.0.0](https://github.com/ZukoG/sentinel-secscan/releases/tag/v1.0.0) was tagged and published. The demo script was later removed from the repo (Day 21), it's a personal recording aid kept outside the project rather than documentation of the system itself. The rest of `docs/` was reviewed against the same bar, requirements, threat model, ADRs, cloud architecture, deployment, monitoring, and roadmap all stayed, each documents or analyzes the real system rather than being a personal aid.
- See the [Architecture](Architecture) page for the data model, infra setup, auth flow, CI, website API, scanner engine, scoring engine, scan orchestration, report generation, history/trend endpoints, threat model, ADRs, API documentation, Terraform/Kubernetes manifests, and deployment/monitoring docs as actually implemented, and the [Build Plan](Build-Plan) page for what's done versus what's next.
- Next up: Day 21, the last day, record, upload, and submit the demo video.

For live, day-to-day progress, check the [Issues](https://github.com/ZukoG/sentinel-secscan/issues) and [Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards rather than this wiki. This wiki covers the parts that don't change every day: what the project is, how it's built, and why.
