# Precued

Live video sessions where each participant sees different content. The host defines roles, stages, and per-role visibility before the call. The server enforces them during it.

> Demo repo: screenshots and overview only. Source: [github.com/PhoenixJai/Precued](https://github.com/PhoenixJai/Precued)

![Same session, same step. Different view per role.](docs/screenshots/01-hero-role-views.png)
*Same session, same step. The CEO role sees the Executive deck and the CTO role sees the Technical deck.*

## How it works

| Step | What happens | Screenshot |
|---|---|---|
| 1. Pick a structure | Start from a demo scenario or a private template | [Template library](docs/screenshots/03-template-library.png) |
| 2. Plan roles | Define Host and guest roles (here: Host, CEO, CTO, COO) | [Template builder](docs/screenshots/04-template-builder.png) |
| 3. Attach content | Upload a PDF; each slide becomes a session step | [Content attached](docs/screenshots/05-content-attached.png) |
| 4. Set visibility | Per step and per role: Original, Replacement, Neutral screen, or Hold previous | [Visibility matrix](docs/screenshots/06-visibility-matrix.png) |
| 5. Map alternates | Map a second deck onto a role in one action | [Role mapping](docs/screenshots/07-role-mapping.png) |
| 6. Run the session | Named invites or shared links per role, with a readiness checklist | [Session roster](docs/screenshots/09-session-roster.png) |
| 7. Audit | Hash-chained access log of who was authorized to see what, with full export | [Audit trail](docs/screenshots/08-audit-trail.png) |

## Screenshots

### Landing
![Landing](docs/screenshots/02-landing.png)

### Template library
![Template library](docs/screenshots/03-template-library.png)

### Template builder
![Template builder](docs/screenshots/04-template-builder.png)

### Content attached
![Content attached](docs/screenshots/05-content-attached.png)

### Visibility matrix
Every participant stays on the same step, even when their content differs.

![Visibility matrix](docs/screenshots/06-visibility-matrix.png)

### Role mapping
![Role mapping](docs/screenshots/07-role-mapping.png)

### Session roster and readiness
![Session roster](docs/screenshots/09-session-roster.png)

### Audit trail
Tamper-evident access log with hash-chain verification.

![Audit trail](docs/screenshots/08-audit-trail.png)

## Stack

Java, Spring Boot, JPA/Hibernate, PostgreSQL (Flyway), React, TypeScript, LiveKit (WebRTC).

## Engineering notes

- 23 Flyway migrations with foreign keys, CHECK constraints, and partial unique indexes
- Spring Boot REST API: 77 endpoints, 33 JPA entities, JPQL fetch joins, pessimistic locking
- Fail-closed, role-based LiveKit track visibility
- About 480 automated tests
- Preview uses the server-side sanitized resolver, not client-side assumptions

## Notes

Demo data is fictional (illustrative Q3 sales decks). AI-assisted development; all generated code reviewed.
