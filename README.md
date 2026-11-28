<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img alt="bytama.my.id — Khori Hutama, Backend Engineer &amp; AppSec Practitioner. I build the parts of the product you never see, and never notice failing." src="./assets/banner-light.svg" width="100%">
</picture>

### `GET /about` · 200 OK

Backend engineer with four years across SaaS and security platforms. I work mainly in TypeScript/NestJS and Go, with PHP when it fits — APIs, data models, authentication, queues, and the unglamorous details that keep systems reliable. Alongside that I do hands-on application security work: testing, incident response, and the reporting that turns findings into fixes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/snapshot-dark.svg">
  <img alt="GET /about response: 4 years in backend, 100+ findings triaged, 15+ PoC engagements, 3 live apps." src="./assets/snapshot-light.svg" width="100%">
</picture>

Full hub → **[bytama.my.id](https://bytama.my.id/)** · [Resume](https://khorihutama.github.io/resume/) · [Blog](https://blog.bytama.my.id/)

### `GET /security` · 200 OK

- **VAPT & application security assessments** — 3 production web applications and 1 staging environment; 100+ findings identified, triaged, and validated: broken access control, XSS, API security issues, misconfigurations, and vulnerable dependencies (CVEs).
- **Incident response — Microsoft 365 & Exchange** — compromised accounts, malicious mail connectors, and email abuse; triage, log analysis, and root cause analysis.
- **Security reporting & remediation tracking** — CVSS scoring, proof-of-concept evidence, risk analysis, and prioritized fixes validated with development teams.

### `GET /projects?status=live` · 200 OK

| App | What it does | Links |
|---|---|---|
| **TumbuhKembang** | Static, mobile-first screening aid with 108 Denver II milestones — no account, no backend. | [Live](https://khorihutama.github.io/tumbuh-kembang/) · [Case study](https://bytama.my.id/projects/tumbuh-kembang/) · [Repo](https://github.com/khorihutama/tumbuh-kembang) |
| **GajiART** | Payroll & cash-advance calculator: pay accrues per day, advances carry forward as debt. | [Live](https://gaji-art.bytama.my.id/) · [Case study](https://bytama.my.id/projects/gaji-art/) · [Repo](https://github.com/khorihutama/gaji-art) |
| **AmbulansKu** | Vibathon build: AI triage in natural Indonesian, then nearby ambulances and facilities via geospatial search. | [Case study](https://bytama.my.id/projects/ambulansku/) · [Repo](https://github.com/khorihutama/ambulansku) |

**Open source / API**

- [`kelana-api`](https://github.com/khorihutama/kelana-api) · [`kelana-web`](https://github.com/khorihutama/kelana-web) — travel booking: Go/Gin API with Redis seat locks, encrypted documents, and mock payments, plus a React + TanStack mobile-first PWA.
- [`hadir`](https://github.com/khorihutama/hadir) — remote-work attendance: NestJS microservices behind one API gateway, RabbitMQ audit logs, MongoDB, Socket.IO notifications.
- [`rukun`](https://github.com/khorihutama/rukun) — permission-first AI assistant for RT administration; Tencent Cloud Hackathon 2026.
- [`kasir-api`](https://github.com/khorihutama/kasir-api) — Go REST API for products and categories.
- [`viewfinder-go`](https://github.com/khorihutama/viewfinder-go) — Windows capture-card viewer in Go with D3D11 rendering and ADB input forwarding.

**Private work (NDA)** — four sanitized case studies: a multi-agent LLM pipeline for DAST findings validation, an application security dashboard, a messaging platform migration, and a marketplace accounting integration → [bytama.my.id/#projects](https://bytama.my.id/#projects)

### `GET /stack` · 200 OK

**Languages & frameworks** · `TypeScript` `Go / Gin` `PHP` `Python` `NestJS` `React / Next.js / Vite` `TanStack` `Tailwind CSS`<br>
**Data & messaging** · `PostgreSQL` `Redis` `Prisma / GORM` `MongoDB` `RabbitMQ` `Socket.IO` `Supabase / PostGIS`<br>
**Infra & delivery** · `Docker / Compose` `Turborepo / pnpm` `Cloudflare Workers` `GitHub Actions` `Vitest / Playwright`

### `GET /writing?limit=4` · 200 OK

- `2026-11-26` [Shrink Docker Desktop's virtual disk on Windows](https://blog.bytama.my.id/shrink-docker-desktop-vhdx-on-windows/)
- `2026-11-23` [Install Go and put it on the PATH](https://blog.bytama.my.id/install-go-and-add-it-to-path/)
- `2026-11-20` [Count and order by a related table in Sequelize](https://blog.bytama.my.id/count-and-order-by-a-related-table-in-sequelize/)
- `2024-06-11` [Change a Postgres enum used by Sequelize](https://blog.bytama.my.id/change-a-postgres-enum-in-sequelize/)

All 13 posts → [blog.bytama.my.id](https://blog.bytama.my.id/)

### `POST /contact` · 201 Created

| field | value |
|---|---|
| email | [khori@bytama.my.id](mailto:khori@bytama.my.id) |
| site | [bytama.my.id](https://bytama.my.id/) |
| resume | [khorihutama.github.io/resume](https://khorihutama.github.io/resume/) |
| blog | [blog.bytama.my.id](https://blog.bytama.my.id/) |
| linkedin | [linkedin.com/in/bukhoriabdul](https://linkedin.com/in/bukhoriabdul) |

<sub>Static snapshot of <a href="https://bytama.my.id/">bytama.my.id</a> data · writing as of 2026-11-27.</sub>
