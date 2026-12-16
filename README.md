# Victor Muthomi

**Senior Backend & DevOps Engineer · Frontend-Fluent**

I’m a pragmatic backend and DevOps engineer who builds reliable systems around real business constraints, then gets them from source to deployable, observable operation. I’m frontend-fluent and can ship complete product surfaces when the problem requires it, but my deepest engineering focus is APIs, data, infrastructure, CI/CD, and production delivery. The projects below are representative samples of my work, not the limits of the problems I can take on.

---

### Selected Systems

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [RotaFlow](https://github.com/muthomi101/rotaflow-backend) | Multi-tenant workforce scheduling. Generates deterministic rosters against role coverage, availability, rest, and consecutive-work constraints; carries fairness across periods and protects published schedules from later edits. | TypeScript, Express, Prisma, PostgreSQL, Docker |
| [MoJobs](https://github.com/muthomi101/MoJobs-backend) | Localized jobs, gigs, advertising, and peer-to-peer commerce. Models marketplace fees and M-Pesa payment flows with retry handling, callback deduplication, and guarded payment-state transitions. | Python, Django REST Framework, PostgreSQL, Docker, Safaricom Daraja |
| [Alcodist Academy](https://github.com/muthomi101/academy-backend) | Trainee learning journals and trainer oversight, with role-aware workflows, revocable JWTs, validated inputs, password-reset safeguards, and containerized deployment. | TypeScript, NestJS, MongoDB, Docker |
| [Alcodist Hub](https://github.com/muthomi101/alcodist-hub-backend) · [web client](https://github.com/muthomi101/alcodist-hub-frontend) · [live site](https://alcodist-hub.vercel.app) | Technical publishing platform for engineering articles and case studies, with author workflows, public reading, comments, and sharing. | Go, Gin, MongoDB · React, Vite |
| [Portfolio](https://victormuthomi-omega.vercel.app) · [source](https://github.com/muthomi101/victormuthomi) | Background, engineering notes, and selected work. | Next.js, TypeScript, React |

---

### How I Engineer

- **Start from domain and operational constraints.** APIs, data models, and deployment choices should follow the behavior the system must guarantee under normal use and failure.
- **Make backend invariants explicit.** Scheduling constraints, payment lifecycles, access boundaries, and account state are represented in code and tested at their decision points.
- **Design for retries and concurrency.** Systems use deterministic generation, transactional state changes, idempotency keys, database locks, and publish/terminal-state protections where the domain calls for them.
- **Automate the path to delivery.** CI should verify code, migrations, dependencies, containers, and runtime behavior—not just compilation.
- **Keep architecture proportional to the problem.** Clear modules and contracts matter; extra layers and abstractions do not earn their keep by existing.
- **Use frontend depth pragmatically.** Frontend experience lets me contribute across product boundaries, integrate APIs directly, and build complete workflows without losing backend and platform focus.

---

### CI, Operations & Developer Tooling

The backend repositories use automated CI gates tailored to their stack: linting, formatting, and type checks; database-backed integration tests and migration verification; dependency and secret scanning; Docker image builds and health/readiness smoke tests; and API-spec drift checks. The Go, NestJS, Django, Express, MongoDB, and PostgreSQL services all include build and validation work appropriate to their environments.

I maintain a focused development environment: a Lua-based Neovim setup with LSP, completion, diagnostics, formatting, testing, and Go debugging; plus OpenCode engineering guidance, review and triage commands, and database MCP helpers. My public [dotfiles](https://github.com/muthomi101/dotfiles) cover the editor, shell, terminal, and multiplexer setup.

---

### Production Mindset

I build with production constraints in mind and measure early-stage systems by correctness under failure, operability, maintainability, and delivery confidence—not raw traffic claims or framework selection. CI, containers, health checks, and deployment configuration are useful evidence, but they do not by themselves prove production operation: monitoring, backups and recovery, traffic behavior, security review, and operational ownership must be demonstrated in the deployed system too.

---

### Contact

- **Email:** [victormuthomi101@gmail.com](mailto:victormuthomi101@gmail.com)
- **Signal:** `+254 710 210 258`
- **Portfolio:** [victormuthomi-omega.vercel.app](https://victormuthomi-omega.vercel.app)
