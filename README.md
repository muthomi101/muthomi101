# Victor Muthomi

**Senior Software Engineer · Full-Stack, Backend & Platform**

I’m a pragmatic, well-rounded software engineer focused on solving real-world problems. I work across product thinking, frontend and backend implementation, data, testing, delivery, and operations—adapting to the problem rather than forcing it into one stack or specialty. The projects below are representative samples of my work, not the limits of the problems I can take on.

---

### Selected Systems

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [RotaFlow](https://github.com/muthomi101/rotaflow-backend) | Multi-tenant workforce scheduling. Generates deterministic rosters against role coverage, availability, rest, and consecutive-work constraints; carries fairness across periods and protects published schedules from later edits. | TypeScript, Express, Prisma, PostgreSQL |
| [MoJobs](https://github.com/muthomi101/MoJobs-backend) | Localized jobs, gigs, advertising, and peer-to-peer commerce. Models marketplace fees and M-Pesa payment flows with retry handling, callback deduplication, and guarded payment-state transitions. | Python, Django REST Framework, PostgreSQL, Safaricom Daraja |
| [Alcodist Academy](https://github.com/muthomi101/academy-backend) | Trainee learning journals and trainer oversight, with role-aware workflows, revocable JWTs, validated inputs, and password-reset safeguards. | TypeScript, NestJS, MongoDB |
| [Alcodist Hub](https://github.com/muthomi101/alcodist-hub-backend) · [web client](https://github.com/muthomi101/alcodist-hub-frontend) · [live site](https://alcodist-hub.vercel.app) | Technical publishing platform for engineering articles and case studies, with author workflows, public reading, comments, and sharing. | Go, Gin, MongoDB · React, Vite |
| [Portfolio](https://victormuthomi-omega.vercel.app) · [source](https://github.com/muthomi101/victormuthomi) | Background, engineering notes, and selected work. | Next.js, TypeScript, React |

---

### How I Engineer

- **Understand the problem before choosing the tool.** Start with users, constraints, and the behavior the system must guarantee.
- **Model business rules explicitly.** Scheduling constraints, payment lifecycles, access boundaries, and account state are represented in code and tested at their decision points.
- **Design for retries and concurrency.** Systems use deterministic generation, transactional state changes, idempotency keys, database locks, and publish/terminal-state protections where the domain calls for them.
- **Keep architecture proportional to the problem.** Clear modules and contracts matter; extra layers and abstractions do not earn their keep by existing.
- **Treat delivery as part of the system.** A change should be verifiable, deployable, and diagnosable—not merely merged.

---

### CI, Operations & Developer Tooling

Each backend repository includes automated CI gates tailored to its stack: linting, formatting, and type checks; database-backed integration tests and migration verification; dependency and secret scanning; Docker image builds with health/readiness smoke tests; and API-spec drift checks across the Go, NestJS, Django, and workforce-scheduling services.

I also maintain a focused development environment: a Lua-based Neovim setup with LSP, completion, diagnostics, formatting, testing, and Go debugging; plus OpenCode engineering guidance, review and triage commands, and database MCP helpers. My public [dotfiles](https://github.com/muthomi101/dotfiles) cover the editor, shell, terminal, and multiplexer setup.

---

### Production Mindset

I build with production constraints in mind and measure early-stage systems by correctness under failure, operability, and maintainability—not raw traffic claims or framework selection. CI, containers, and deployment configuration are useful evidence, but they do not by themselves prove production operation: monitoring, backups and recovery, traffic behavior, security review, and operational ownership must be demonstrated in the deployed system too.

---

### Contact

- **Email:** [victormuthomi101@gmail.com](mailto:victormuthomi101@gmail.com)
- **Signal:** `+254 710 210 258`
- **Portfolio:** [victormuthomi-omega.vercel.app](https://victormuthomi-omega.vercel.app)
