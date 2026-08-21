# Build Plan

A 21 day plan, one commit worthy chunk of work per day, grouped into 3
milestones. Live status lives on the
[Issues](https://github.com/ZukoG/sentinel-secscan/issues) and
[Milestones](https://github.com/ZukoG/sentinel-secscan/milestones) boards.
This page is the reference for what each day covers and why; check GitHub
for whether it's actually done yet.

## Week 1: Foundation & Core Domain (cyber-weighted)
| Day | Focus | Elective | Tracking |
|---|---|---|---|
| 1 | Project scaffolding & SRS | Both | Done, merged via [PR #1](https://github.com/ZukoG/sentinel-secscan/pull/1) |
| 2 | Database design & entities | Cyber | Done, merged via [PR #25](https://github.com/ZukoG/sentinel-secscan/pull/25) |
| 3 | Containerize the dev environment | Cloud | Done, merged via [PR #26](https://github.com/ZukoG/sentinel-secscan/pull/26) |
| 4 | Authentication (JWT + BCrypt) | Cyber | Done, merged via [PR #27](https://github.com/ZukoG/sentinel-secscan/pull/27) |
| 5 | Basic CI pipeline | Cloud | Done, merged via [PR #30](https://github.com/ZukoG/sentinel-secscan/pull/30) |
| 6 | Website management endpoints | Cyber | Done, merged via [PR #33](https://github.com/ZukoG/sentinel-secscan/pull/33) |
| 7 | Scanner engine skeleton + Strategy pattern | Cyber | Done, merged via [PR #34](https://github.com/ZukoG/sentinel-secscan/pull/34) |

## Week 2: Scanner Depth, Scoring, Reporting (cyber-weighted)
| Day | Focus | Elective | Tracking |
|---|---|---|---|
| 8 | More passive checks (headers, SSL, HSTS) | Cyber | Done, merged via [PR #35](https://github.com/ZukoG/sentinel-secscan/pull/35) |
| 9 | More passive checks + unit tests | Cyber | Done, merged via [PR #36](https://github.com/ZukoG/sentinel-secscan/pull/36) |
| 10 | CI hardening: SAST + dependency scanning | Both | Done, merged via [PR #37](https://github.com/ZukoG/sentinel-secscan/pull/37) |
| 11 | Scoring engine | Cyber | Done, merged via [PR #40](https://github.com/ZukoG/sentinel-secscan/pull/40) |
| 12 | Scan orchestration + persistence | Cyber | Done, merged via [PR #43](https://github.com/ZukoG/sentinel-secscan/pull/43) |
| 13 | Report generation (PDF) | Cyber | Done, merged via [PR #46](https://github.com/ZukoG/sentinel-secscan/pull/46) |
| 14 | Historical comparison + trend endpoint | Cyber | Done, merged via [PR #47](https://github.com/ZukoG/sentinel-secscan/pull/47) |

## Week 3: Cloud, Threat Modeling, Docs, and a Working Demo (cloud-weighted)
Reviewers are grading a working demo, not a finished enterprise product.
This week is ordered so the app is demo ready by Day 19, with Days 20 to
21 reserved purely for polish and the video. Day 19's own full
end-to-end smoke test confirmed this held: register, add a website,
scan, view findings, download the report, all still work on a clean
checkout after 19 days of changes.

| Day | Focus | Elective | Tracking |
|---|---|---|---|
| 15 | Threat model (STRIDE) | Cyber | Done, merged via [PR #48](https://github.com/ZukoG/sentinel-secscan/pull/48) |
| 16 | Architecture Decision Records | Both | Done, merged via [PR #51](https://github.com/ZukoG/sentinel-secscan/pull/51) |
| 17 | OpenAPI/Swagger documentation | Both | Done, merged via [PR #52](https://github.com/ZukoG/sentinel-secscan/pull/52) |
| 18 | Terraform + Kubernetes manifests (documentation grade) | Cloud | Done, merged via [PR #53](https://github.com/ZukoG/sentinel-secscan/pull/53) |
| 19 | Deployment guide, cloud architecture doc, monitoring plan, full smoke test | Cloud | Done, merged via [PR #54](https://github.com/ZukoG/sentinel-secscan/pull/54) |
| 20 | Roadmap, final README, demo script | Both | Done, merged via [PR #55](https://github.com/ZukoG/sentinel-secscan/pull/55); [v1.0.0](https://github.com/ZukoG/sentinel-secscan/releases/tag/v1.0.0) tagged |
| 21 | Record, upload, submit | Both | [#21](https://github.com/ZukoG/sentinel-secscan/issues/21) |

## Notes
- Day 18's Terraform/k8s work is scoped as documentation grade. It proves
  IaC and orchestration understanding, but doesn't need to run against a
  live cloud account unless there's spare time on Day 21.
- If a day slips, the plan is to compress two days into one honest commit
  rather than backfill fake daily activity.
- ADR numbering didn't wait for Day 16: [`0001`](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/adr/0001-dependency-scanning-trivy-over-owasp-dependency-check.md)
  was written alongside Day 10, when that decision was actually made,
  rather than batched later. Day 16's three ADRs
  ([`0002`](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/adr/0002-use-postgresql-as-the-primary-datastore.md) postgres,
  [`0003`](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/adr/0003-jwt-over-server-side-sessions.md) JWT-over-sessions,
  [`0004`](https://github.com/ZukoG/sentinel-secscan/blob/main/docs/adr/0004-strategy-pattern-for-the-scanner-engine.md) strategy-pattern)
  continued from `0002`.
- Every PR from Day 15 onward merges with `--merge`, never `--squash`;
  see [Contributing](Contributing#merging) for why.
