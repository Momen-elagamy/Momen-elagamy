<img src="banner.svg" width="100%" alt="Momen Elagamy — Full-Stack Developer, Python/Django and FastAPI" />

<h1 align="center">Hi 👋, I'm Momen Elagamy</h1>

<h3 align="center">Full-Stack Developer · Python/Django &amp; FastAPI</h3>

<p align="center">I build Django and FastAPI services where correctness under concurrency matters, and write the tests that prove it.</p>

---

## 👨‍💻 About Me

- 🔭 Currently building **[Dokkan](https://github.com/Momen-elagamy/catalog-mcp)** — an Arabic-first shop catalogue with an AI assistant over it, FastAPI and React, live at [catalog-mcp-xi.vercel.app](https://catalog-mcp-xi.vercel.app)
- 💬 Ask me about **Django ORM concurrency, DRF permissions, FastAPI, and Arabic/RTL front ends**
- 📍 Based in Egypt, open to backend and full-stack roles
- 📫 Email **[momenelagamy12@gmail.com](mailto:momenelagamy12@gmail.com)**
- 📄 [Download my CV](https://momen-elagamy.pages.dev/assets/Momen-Elagamy-CV.pdf?v=54)
- 🌐 Portfolio **[momen-elagamy.pages.dev](https://momen-elagamy.pages.dev/)**

---

## 🌐 Connect With Me

<p align="center">
  <a href="https://linkedin.com/in/momen-elagamy-867192223"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:momenelagamy12@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Email" /></a>
  <a href="https://github.com/Momen-elagamy"><img src="https://skillicons.dev/icons?i=github" alt="GitHub" /></a>
</p>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,django,fastapi,postgres,mysql,redis,docker,git,github,githubactions,linux,js,react,tailwind,html,css&perline=8" alt="Python, Django, FastAPI, PostgreSQL, MySQL, Redis, Docker, Git, GitHub, GitHub Actions, Linux, JavaScript, React, Tailwind CSS, HTML, CSS" />
</p>

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Momen-elagamy&show_icons=true&hide_rank=true&hide_border=true&theme=github_dark&custom_title=Momen%20Elagamy%27s%20GitHub%20Stats" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Momen-elagamy&layout=compact&hide_border=true&theme=github_dark" alt="Most used languages" />
</p>

---

## 🚀 Selected work

| Project | Stack | What is interesting in it |
| --- | --- | --- |
| **[Catalog MCP](https://github.com/Momen-elagamy/catalog-mcp)** | FastAPI, SQLAlchemy, PostgreSQL, Redis, Celery, MCP SDK, React, TypeScript | One catalogue served two ways: a public `GET /shops/{slug}/catalog.json` cached in Redis and rebuilt by a Celery task when a price or stock value changes, and an MCP server at `/mcp` exposing `search_products`, `get_stock` and `get_policy`, with every tool call recorded and streamed to the owner dashboard. [Live demo](https://catalog-mcp-xi.vercel.app) |
| **[VoltWay](https://github.com/Momen-elagamy/voltway)** | Django, DRF, PostgreSQL, Redis, Celery, Channels | Double-booking on concurrent charger reservations: the connector row is locked with `select_for_update` inside an atomic transaction, and a booking with no end time counts as a fixed two-hour slot so one stale reservation cannot block a charger. Wallet debits, credits and refunds serialize on a locked wallet row. A threaded test asserts exactly one of two simultaneous bookings wins. |
| **[Medica](https://github.com/Momen-elagamy/Medica)** | Django, DRF, PostgreSQL, Docker | Bilingual English/Arabic listing API with filter, search and ordering over both language fields, and detail serializers that nest related records instead of extra round trips. Multi-service Docker Compose (Postgres, Redis, Celery worker and beat) behind nginx, non-root gunicorn image. |
| **[Smart Task Manager](https://github.com/Momen-elagamy/smart_task_manager)** | Django, DRF, Channels | File upload on a task board closed off with an extension allowlist, a blocklist of executable types and a 10 MB cap enforced at model validation, with tests for the wrong type, an oversized file and another user's attachment. |
| **[Digital Subscriptions Manager](https://github.com/Momen-elagamy/Digital-Subscriptions-Manager)** | Django, DRF | Per-user isolation: every queryset scoped to `request.user` and the owner forced on create. Invoice PDFs with ReportLab, monthly and yearly spend aggregated in the database with `TruncMonth`/`TruncYear` instead of summed in Python. |
| **[E-Commerce API](https://github.com/Momen-elagamy/eshop)** | Django, DRF | Cart totals computed in `Decimal` rather than float, and every cart mutation scoped to the owner's cart so one user cannot edit another's items. |
| **[Library Management Website](https://github.com/Momen-elagamy/library-manager)** | Django | Borrowing flow that refuses an unavailable book and stamps a two-week return date, with staff seeing all loans and a regular user only their own. |

**ERP/CRM system** — Django/DRF, PostgreSQL, React · freelance, Dec 2025 – May 2026 · private repo. Sales, purchasing, inventory, pricing, expenses and reporting, delivered to run on the client's own machine instead of a hosted server.

**CareLink** — Supabase, PostgreSQL, React · graduation project. I built the Supabase backend and the React web front end; teammates built the Flutter app.

---

## Now

- Software Engineering graduate, Mansoura University (2026).
- Six months of commercial freelance backend work on an ERP/CRM system.
- Open to backend and full-stack roles, and freelance Django work: [momenelagamy12@gmail.com](mailto:momenelagamy12@gmail.com)
