<h1>Reagan Mwangi</h1>

<p><b>Full-stack software engineer · Nairobi, Kenya</b></p>

<p>I design and ship multi-tenant platforms, AI tooling and native apps end to end, in <b>.NET</b>, <b>Python</b>, <b>TypeScript</b> and <b>React</b>. I go from the domain model and API design to the interface, the CI pipeline and production. Everything I build is tested first, isolated by design and observable once it's live.</p>

<p>
  <a href="https://reagan203.github.io/portfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-reagan203.github.io-111?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/reagan-mwangi-907a33250"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Reagan%20Mwangi-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://deepcore.hashnode.dev"><img alt="Blog" src="https://img.shields.io/badge/Blog-deepcore.hashnode.dev-2962FF?style=flat-square&logo=hashnode&logoColor=white"></a>
  <a href="mailto:reaganm746@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-reaganm746%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

**Jump to:** [.NET & C#](#net--c) · [Python & AI](#python--ai) · [TypeScript & React](#typescript--react) · [How I work](#how-i-work)

Work projects are private, so they have no links, but I'm happy to walk through any of them.

---

## .NET & C#

**Plugin engine for multi-tenant SaaS** · <sub>built at work · private</sub><br>
*Problem:* every company using a business product wants its own tabs, buttons, validations and integrations, but nobody can hand-review third-party code for every tenant.<br>
*What's different:* an app-store model for business software. Every plugin is checked automatically, runs in a sealed sandbox with no network or files and strict limits, and calls the host through one audited door. High-risk permissions need a second admin. It ships as NuGet and npm packages with an in-browser SDK Studio and a CLI.<br>
<sub>C# · .NET 10 · TypeScript · sandboxing</sub>

**Applicant tracking system** · <sub>built at work · private</sub><br>
*Problem:* staffing companies need one platform for many agencies, with strict data separation and compliance rules.<br>
*What's different:* Onion architecture on .NET 10, with architecture tests that fail the build when a layer reaches across. Tenant filters, permissions, soft delete, audit, consent and quiet hours are enforced in the core. Integration tests run on real PostgreSQL in Testcontainers.<br>
<sub>C# · .NET 10 · PostgreSQL · React 19 · TanStack</sub>

**[Sentinel](https://github.com/reagan203/sentinal-)**<br>
*Problem:* when production degrades, engineers spend hours correlating dashboards, deploys and code before they can start on a fix.<br>
*What's different:* it starts from a symptom, names the root cause with evidence, sandbox-tests its own fix and ships it with human approval. It finishes only when live metrics prove recovery, and rolls back if they don't.<br>
<sub>C# · .NET 10 · OpenTelemetry · Prometheus · Docker</sub>

**[ScreenCast Presenter](https://github.com/reagan203/ScreenCast-Presenter-Utility)**<br>
*Problem:* sharing a whole screen to a TV or a Zoom call exposes notifications, private windows and every app switch.<br>
*What's different:* it presents exactly one window, screen or region, can create a virtual "Zoom screen" without a second monitor, and idles at about 15 MB on x64 and Arm64.<br>
<sub>C# · .NET 10 · Windows</sub>

**Assessment platform** · <sub>private</sub><br>
*Problem:* organisations need to run assessments securely and turn the results into reports people can act on.<br>
*What's different:* passwordless OTP magic-link sign-in, PDF reports generated in code with QuestPDF, Excel exports, and explicit SQL through Dapper on SQL Server.<br>
<sub>C# · .NET 8 · SQL Server · Dapper · React 19</sub>

## Python & AI

**Global Commerce Platform** · <sub>private · demo on request</sub><br>
*Problem:* shops run one system at the till, another online and a spreadsheet for stock, and reconcile it all at month end.<br>
*What's different:* one catalogue, one stock count and one set of double-entry books across tills, QR table ordering and web shops. Tills keep selling offline, a test proves no tenant can read another's data, and the UI speaks English, Swahili, Arabic and Hebrew.<br>
<sub>Python · FastAPI · React · TypeScript · Nx</sub>

**PesaMoja** · <sub>private · demo on request</sub><br>
*Problem:* personal finance apps aren't built around how people in Kenya actually move money: M-Pesa, chat and voice.<br>
*What's different:* M-Pesa built in, with web, React Native, Telegram and voice clients over one Clean Architecture API. It has 1,400+ backend and ~300 frontend tests, and runs in production behind Cloudflare with drilled restores.<br>
<sub>Python · FastAPI · React · Bun · PostgreSQL</sub>

**AI CV parser** · <sub>built at work · private</sub><br>
*Problem:* LLM résumé parsers are fast but confidently wrong, and there's no way to tell which fields to trust.<br>
*What's different:* every field is extracted twice, by an LLM and by a deterministic parser, then reconciled. Each value shows who found it, whether the other method agreed, and where it sits in the document.<br>
<sub>Python · FastAPI · LLM · Celery · React</sub>

**Candidate import & CRM middleware** · <sub>built at work · private</sub><br>
*Problem:* a recruiting CRM matches imports on a single field, but one candidate can be known by ten identifiers, so imports create duplicates.<br>
*What's different:* identity is resolved across all ten identifiers before anything is sent, and records are updated by explicit ID. The importer holds no CRM credential; everything goes through a middleware built as four rings, with its dependency direction enforced by CI.<br>
<sub>Python 3.12 · FastAPI · OAuth</sub>

**[Nine](https://github.com/reagan203/nime)**<br>
*Problem:* website assistants are faceless chat boxes or paid, cloud-rendered avatars.<br>
*What's different:* a voice-enabled animated character generated, inpainted, matted and rigged entirely with open models on a 6 GB laptop GPU, shipped as one HTML file.<br>
<sub>Python · SDXL · Blender · JavaScript</sub>

## TypeScript & React

**Shared web framework** · <sub>built at work · private</sub><br>
*Problem:* several web apps each re-implemented auth, permissions, API calls and real-time updates, and drifted apart.<br>
*What's different:* all of it was extracted into one versioned package every app installs, with the full commit history moved along so blame still explains every line.<br>
<sub>TypeScript · React · Redux Toolkit · SignalR · Bun</sub>

**[Secure Messenger Desktop](https://github.com/reagan203/Secure-Messenger-Desktop)**<br>
*Problem:* desktop chat clients slow down with long histories and often expose Node to the renderer.<br>
*What's different:* virtualised lists, full-text search over local SQLite, and a locked-down preload bridge with sanitised IPC errors, all behind one typecheck, test and build pipeline.<br>
<sub>TypeScript · Electron · React · SQLite</sub>

---

## How I work

- **Tests first.** No production code without a failing test that needs it, and migrations are checked against the real database engine.
- **Architecture that holds.** Dependencies point inwards, and architecture tests fail the build when a layer reaches across.
- **Provable isolation.** Tenant and user boundaries are enforced in code and proven by tests on every build.
- **Observable by default.** Structured logs and OpenTelemetry traces and metrics from day one.
- **Docs ship with the code.** Runbooks, decision records and threat models change in the same commit as the behaviour.

<p>
  <img alt=".NET, C#, Python, FastAPI, TypeScript, React, Bun, PostgreSQL, Redis, Docker" src="https://skillicons.dev/icons?i=dotnet,cs,py,fastapi,ts,react,bun,postgres,redis,docker&perline=10">
</p>

<sub>Open to senior engineering roles and well-scoped contract work. <a href="mailto:reaganm746@gmail.com">reaganm746@gmail.com</a> · <a href="https://reagan203.github.io/portfolio/">Portfolio</a></sub>
