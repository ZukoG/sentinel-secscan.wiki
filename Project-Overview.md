# Project Overview

## What this is
Sentinel lets a registered user submit a website URL and receive an
automated, passive only security assessment: a set of findings across
several checks, an aggregate score and risk rating, and a downloadable PDF
report. Users can view scan history and track score trends for a website
over time.

## Why two electives
| Elective | What it's graded on |
|---|---|
| Cybersecurity (primary) | Correctness and depth of the passive checks, scoring model, threat model, secure coding (auth, input handling) |
| Cloud Computing (secondary) | Containerization, CI/CD, IaC (Terraform/k8s), architecture documentation. Must be independently reviewable without reading the scanner logic. |

## Tech stack
- Backend: Java 25, Spring Boot 4.1, Spring Security, Spring Data JPA, Hibernate, Maven
- Database: PostgreSQL, schema managed with Flyway migrations
- Frontend: React (added later in the build, not a Day 1 priority)
- Auth: JWT + BCrypt
- Cloud/infra: Docker, Docker Compose, GitHub Actions, Terraform, Kubernetes manifests (infra can be documentation grade rather than a live deployment)

## Repo layout
The plan is to keep the two electives separable: a `backend/` tree for the
cybersecurity side and an `infra/` tree for the cloud side, so either can be
reviewed without touching the other. As of Day 2 the Spring Boot scaffold
still lives at the repo root (`src/main`, `src/test`, `pom.xml`), matching
the default Maven layout. The `backend/` / `infra/` split gets introduced
once infra work starts (Day 3, Docker Compose).

```
docs/                                   SRS, threat model, API docs, deployment guide, ADRs
src/main/java/.../domain/               core JPA entities and enums (Day 2)
src/main/resources/db/migration/        Flyway migrations (Day 2)
src/                                    Spring Boot application (current, root-level Maven layout)
infra/                                  planned: Docker, Terraform, k8s manifests, CI config
```

## Safety framing
Sentinel never performs active attacks, exploitation, brute force, or
anything offensive. Every check is passive: it only inspects a target's
already exposed, observable configuration (response headers, certificate
metadata, cookie flags, redirect chains) the same way a normal browser
visit would. This is a permanent design constraint, not a v1 limitation.
See the [Requirements](Requirements) page for the formal version of this
rule (NFR-1).
