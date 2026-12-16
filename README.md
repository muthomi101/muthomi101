# Victor Muthomi

Backend engineer building products where business rules and state transitions matter: workforce scheduling, payments, identity, and learner progress. I focus on making those rules explicit, testable, and operable—not just exposing endpoints.

## Selected work

| Project | Problem and engineering focus | Stack |
| --- | --- | --- |
| [RotaFlow](https://github.com/muthomi101/rotaflow-backend) | Multi-tenant workforce scheduling. Generates deterministic rosters against role coverage, availability, rest and consecutive-work constraints; carries fairness across periods and protects published schedules from later edits. | TypeScript, Express, Prisma, PostgreSQL |
| [MoJobs](https://github.com/muthomi101/MoJobs-backend) | Localized jobs, gigs, advertising, and peer-to-peer commerce. Implements marketplace fees and M-Pesa payment flows with retry handling, callback deduplication, and guarded payment-state transitions. | Python, Django REST Framework, PostgreSQL, Safaricom Daraja |
| [Alcodist Academy](https://github.com/muthomi101/academy-backend) | Learning and mentorship workflows: trainee registration, dated journals, trainer review, and account activation. Includes role-aware access, revocable JWTs, validation, and password-reset safeguards. | TypeScript, NestJS, MongoDB |
| [Alcodist Hub](https://github.com/muthomi101/alcodist-hub-backend) · [web client](https://github.com/muthomi101/alcodist-hub-frontend) · [live site](https://alcodist-hub.vercel.app/) | A technical publishing platform for engineering articles and case studies, with author workflows, public reading, comments, and sharing. | Go, Gin, MongoDB; React, Vite |
| [Portfolio](https://victormuthomi-omega.vercel.app/) · [source](https://github.com/muthomi101/victormuthomi) | Background, selected systems, and engineering focus. | Next.js, TypeScript, React |

## Engineering priorities

- **Preserve domain invariants.** Scheduling is deterministic and refuses incomplete coverage; publishing locks historical schedules. Payments use idempotency keys, database transactions, and terminal-state guards to make retries and duplicate callbacks safer.
- **Make authorization and data boundaries explicit.** Organization-scoped access, role-aware workflows, validated inputs, and revocable credentials are implemented at the API boundary rather than left to convention.
- **Build for operation as well as development.** Across the projects, the repositories include combinations of database migrations, health/readiness endpoints, containerized environments, API specifications, and automated checks.
- **Prefer evidence over labels.** I value small, reviewable domain models and tests around business rules over claims based on a framework or architecture diagram.

## Production-readiness stance

These projects show production-oriented engineering practices, but source code and CI configuration alone do not prove that a service is production-ready. Readiness also depends on the deployed environment, monitoring and alerting, backup and recovery, security review, traffic characteristics, and operational ownership. I keep those claims separate from what can be verified in a repository.

## Writing and contact

- [Alcodist Hub](https://alcodist-hub.vercel.app/) — technical articles, design documents, and engineering case studies
- [Email](mailto:victormuthomi101@gmail.com)
- Signal: `+254 710 210 258`
