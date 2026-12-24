<div align="center">

# Momen Elagamy

**Python backend developer · Django · DRF · PostgreSQL**

I build Django/DRF services where correctness under concurrency matters, and write the tests that prove it: row-locked bookings and wallet debits, tokens invalidated on password change, permission checks that fail loudly.

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1400&color=9B85FF&center=true&vCenter=true&width=560&lines=Django+%2F+DRF+APIs+that+hold+under+concurrency;Row-locked+reservations+and+wallet+debits;Tests+that+prove+it%2C+not+just+claims" alt="">

[![Portfolio](https://img.shields.io/badge/Portfolio-momen--elagamy.pages.dev-7C5CF5?style=flat-square)](https://momen-elagamy.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Momen%20Elagamy-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/momen-elagamy-867192223)
[![Email](https://img.shields.io/badge/Email-momenelagamy12%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:momenelagamy12@gmail.com)

</div>

## Stack

**Backend**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django%20REST-A30000?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Channels](https://img.shields.io/badge/Django%20Channels-092E20?style=flat-square&logo=django&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)

**Data**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

**Auth and testing**  
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

**Tooling**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Selected work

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

## Languages in my public repos

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Momen-elagamy&layout=compact&langs_count=6&bg_color=0D0D0F&border_color=232329&title_color=9B85FF&text_color=E4E4E7" alt="Top languages">

</div>

## Now

- Software Engineering graduate, Mansoura University (2026).
- Six months of commercial freelance backend work on an ERP/CRM system.
- Open to backend roles and freelance Django work: [momenelagamy12@gmail.com](mailto:momenelagamy12@gmail.com)
