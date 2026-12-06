<h1>Reagan Mwangi</h1>

<p><b>Full-stack software engineer · Nairobi, Kenya</b></p>

<p>I design and ship multi-tenant platforms, AI tooling and native apps end to end, in <b>.NET</b>, <b>Python</b>, <b>TypeScript</b> and <b>React</b>. I go from the domain model and API design to the interface, the CI pipeline and production. Everything I build is tested first, isolated by design and observable once it's live.</p>

<p>
  <a href="https://reagan203.github.io/portfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-reagan203.github.io-111?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/reagan-mwangi-907a33250"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Reagan%20Mwangi-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://deepcore.hashnode.dev"><img alt="Blog" src="https://img.shields.io/badge/Blog-deepcore.hashnode.dev-2962FF?style=flat-square&logo=hashnode&logoColor=white"></a>
  <a href="mailto:reaganm746@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-reaganm746%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

### Products

| | What it is | Stack |
| --- | --- | --- |
| **Global Commerce Platform**<br><sub>Private · demo on request</sub> | Multi-tenant commerce for restaurants, supermarkets and online shops: one catalogue, one stock count and one set of double-entry books across tills, QR table ordering and web shops. Tills keep selling offline, and a test walks every route to prove no tenant can read another's data. Speaks English, Swahili, Arabic and Hebrew. | Python · FastAPI · React · TypeScript · Nx |
| **PesaMoja**<br><sub>Private · demo on request</sub> | Personal finance for Kenya with M-Pesa built in. Web, React Native, Telegram and voice clients over a Clean Architecture FastAPI backend, with 1,400+ backend and ~300 frontend tests. Runs in production on Docker Compose behind Cloudflare, with drilled restores. | FastAPI · React · Bun · PostgreSQL · Redis |
| [**Sentinel**](https://github.com/reagan203/sentinal-) | An autonomous reliability engineer. It starts from a production symptom, traces telemetry, deployments and code to a root cause, tests a fix in a sandbox and opens the pull request. It's done only when live metrics confirm recovery, and it rolls back if they don't. | C# · .NET 10 · PostgreSQL · OpenTelemetry · Prometheus |
| [**ScreenCast Presenter**](https://github.com/reagan203/ScreenCast-Presenter-Utility) | A Windows tray app that presents one window, screen or region to a TV or a Zoom call while the rest of the desktop stays private. About 15 MB idle, x64 and Arm64. | C# · .NET 10 · Windows |
| [**Nine**](https://github.com/reagan203/nime) | A website mock with a voice-enabled, animated assistant. Its avatar was generated, inpainted, matted and rigged with open models running locally on a 6 GB GPU. | JavaScript · Python · SDXL · Blender |
| [**Secure Messenger Desktop**](https://github.com/reagan203/Secure-Messenger-Desktop) | A real-time Electron chat client with virtualised lists, full-text search over SQLite and a locked-down IPC bridge, covered by Jest. | TypeScript · Electron · React · Redux Toolkit |

### Professional work

Built for employers and clients; the code is private.

- **Applicant tracking system.** A multi-tenant ATS for staffing companies on an Onion-architecture .NET 10 API, with architecture tests, tenant-scoped telemetry and shared security, email and SMS libraries.
- **Meeting AI language model.** A decoder-only transformer built from first principles in PyTorch, including LoRA fine-tuning of a 3B model and a meeting-intelligence and translation API.
- **AI CV parser.** Every résumé is parsed by an LLM and by a rule-based parser, then reconciled, so each value has a source and an agreement flag.
- **Printer fleet manager.** Multi-tenant SNMP monitoring with threshold alerts and SLA tracking, as a web app and a Tauri desktop app (.NET 10, Aspire, TimescaleDB).

### How I work

- **Tests first.** No production code without a failing test that needs it, and migrations are checked against the real database engine.
- **Architecture that holds.** Dependencies point inwards, and architecture tests fail the build when a layer reaches across.
- **Provable isolation.** Tenant and user boundaries are enforced in code and proven by tests on every build.
- **Observable by default.** Structured logs and OpenTelemetry traces and metrics from day one.
- **Docs ship with the code.** Runbooks, decision records and threat models change in the same commit as the behaviour.

### Stack

<p>
  <img alt=".NET, C#, Python, FastAPI, TypeScript, React, Node.js, Bun, PostgreSQL, Docker, Linux" src="https://skillicons.dev/icons?i=dotnet,cs,py,fastapi,ts,react,nodejs,bun,postgres,docker,linux&perline=11">
</p>

**Backend:** C#, ASP.NET Core, EF Core, Python, FastAPI, SQLAlchemy, Node.js<br>
**Frontend:** TypeScript, React, Tailwind CSS, Vite, Bun, Electron, React Native<br>
**Data and ops:** PostgreSQL, SQL Server, TimescaleDB, Redis, Docker, OpenTelemetry, Prometheus, GitHub Actions<br>
**AI:** PyTorch, LoRA fine-tuning, LLM integration, local diffusion pipelines

---

<sub>Open to senior engineering roles and well-scoped contract work. <a href="mailto:reaganm746@gmail.com">reaganm746@gmail.com</a> · <a href="https://reagan203.github.io/portfolio/">Portfolio</a> · <a href="https://github.com/reagan203?tab=repositories">All repositories</a></sub>
