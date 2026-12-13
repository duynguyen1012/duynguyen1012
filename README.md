<div align="center">

# Nguyen Duc Duy

**Software Engineering Intern** | Application Development & Security · Python (FastAPI), Java, C# (.NET MVC), JavaScript, SQL & Docker · **CMC University** (`2024–2027`)

[![Portfolio & CV](https://img.shields.io/badge/🌐_Portfolio_%26_CV-duynguyen1012.github.io-2563EB?style=for-the-badge)](https://duynguyen1012.github.io/duynguyen1012/)
[![Playwright E2E](https://img.shields.io/badge/Playwright_E2E-12%2F12_PASS-2ea043?style=for-the-badge&logo=playwright&logoColor=white)](https://github.com/duynguyen1012/vietnam-travel-planner)
[![Pytest Suite](https://img.shields.io/badge/Pytest_CI-30%2F30_PASS_%7C_91.8%25_Cov-0ea5e9?style=for-the-badge&logo=pytest&logoColor=white)](https://github.com/duynguyen1012/biometric-etl)
[![Node Coverage](https://img.shields.io/badge/Node_Test-99.43%25_Coverage-059669?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/tests/plannerCore.test.mjs)
[![Secret Guard](https://img.shields.io/badge/CI_Secret_Guard-0_Leaks-7C3AED?style=for-the-badge)](https://github.com/duynguyen1012/biometric-etl/blob/main/.github/workflows/ci.yml)

**Contact:** [duyndpht@gmail.com](mailto:duyndpht@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ducduynguyen1012) · [Live Portfolio & Certs](https://duynguyen1012.github.io/duynguyen1012/)

</div>

---

### Application Engineering & Security Focus

- **Backend, Web & Data Integrity:** Building **Python (FastAPI)** pipelines backed by **SQLite (concurrent read/write)** with **duplicate-safe data updates**, **database integrity check & recovery**, **strict input data validation**, **sensor anomaly & noise filtering**, **Interactive API Docs (Swagger)**, **Docker**, and **AI data query integration**, alongside **Modular JavaScript** **Offline-capable Web Apps (PWA)**, **React Native (Expo)** apps, and **C# (.NET MVC)** services.
- **Application Security & Automated Testing:** Implementing **Secure API Authentication**, **XSS input sanitization**, **safe Excel/CSV export protection**, **automated secret & PII leak checks**, and **automatic retry on network/server errors** — each locked in by self-written **Pytest** (`91.8%`), **Playwright E2E** (`12/12`), and **Node Test** (`99.43%`) suites with `>= 90%` GitHub Actions CI gates.

---

### Flagship & Practice Repositories

| Project | Engineering & Architecture | Verified Security & Testing | Quick Links |
| :--- | :--- | :--- | :--- |
| **[biometric-etl](https://github.com/duynguyen1012/biometric-etl)**<br/>*Backend / Application Developer* | Scheduled Python pipeline pulling wearable sleep, resting heart rate & workout logs via REST API after **sensor anomaly & noise filtering** and **strict input data validation**, storing into a 4-table **SQLite (concurrent read/write)** database (**duplicate-safe data updates**), serving a **FastAPI + Chart.js** dashboard, **Interactive API Docs (Swagger)**, **Docker** image, and **AI data query integration**. | • **30/30 Pytest PASS** (**`91.8%` coverage**, `--cov-fail-under=90`) + `0` Ruff warnings<br/>• **Secure API Authentication**, **automated secret & PII leak checks**, masked user IDs, **automatic retry on network/server errors**, **database integrity check & recovery** & 70-day simulated E2E | [Live Dashboard](https://duynguyen1012.github.io/biometric-etl/) · [API Docs (Swagger)](https://duynguyen1012.github.io/biometric-etl/api.html) · [Design Docs](https://github.com/duynguyen1012/biometric-etl/blob/main/docs/SYSTEM_SPEC_AND_QA_STRATEGY.md) · [Tests](https://github.com/duynguyen1012/biometric-etl/tree/main/tests) |
| **[vietnam-travel-planner](https://github.com/duynguyen1012/vietnam-travel-planner)**<br/>*Web Application Developer* | **Offline-capable Web App (PWA)** built with **Modular JavaScript** across 6 destinations (`36` landmarks) featuring **Leaflet** distance maps (`km`), live **Open-Meteo** weather, 5-currency conversion (`VND–KRW`), `<60m` schedule overlap alerts & zero-drift **Splitwise** settlement. | • **24/24 Unit/Static PASS** (**`99.43%` line / `98.41%` func**) + **12/12 Playwright E2E PASS**<br/>• **XSS input sanitization** & **safe Excel/CSV export protection**, `22/22` browser Test Runner, **8 resolved bug reports** & feature specs | [Live Web](https://duynguyen1012.github.io/vietnam-travel-planner/) · [Test Runner](https://duynguyen1012.github.io/vietnam-travel-planner/qa-report.html) · [8 Bug Reports](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/QA_TEST_PLAN_AND_BUG_REPORTS.md) · [Feature Specs](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/BA_SRS_AND_USER_STORIES.md) |
| **[food-manager-app](https://github.com/duynguyen1012/food-manager-app)** *(React Native Expo · SQLite)* | Offline-first inventory & menu app queueing mutations (`SYNCED / PENDING_*`) and reconciling on reconnect. | • Reconnect ID deduplication, stock boundary rules (`Min Price <= Max Price`), foreign-key delete guards & CI typecheck | [GitHub Repo](https://github.com/duynguyen1012/food-manager-app) |
| **[course-manager-app](https://github.com/duynguyen1012/course-manager-app)** *(React Native Expo · REST API)* | Mobile course catalog connected to a `categories -> courses` REST API with MP4 trailer playback. | • **3/3 Node unit tests PASS** on price/duration bounds & `1:N` foreign-key delete guard + `Loading / Empty / Error` UI states | [GitHub Repo](https://github.com/duynguyen1012/course-manager-app) |
| **[discord-multipurpose-bot](https://github.com/duynguyen1012/discord-multipurpose-bot)** *(Python · SQLite · aiohttp)* | Modular Discord bot with CustomTkinter control panel and `X-API-Key` protected HTTP telemetry endpoint. | • Pytest CI suite (`5` checks) covering `401/403/400` API auth & malformed JSON boundaries, SQLite XP writes & anti-scam regex | [GitHub Repo](https://github.com/duynguyen1012/discord-multipurpose-bot) · [Test Cases](https://github.com/duynguyen1012/discord-multipurpose-bot/blob/main/docs/test_cases.md) |

---

### Core Stack

- **Languages & Application Development:** `Python / FastAPI`, `Java`, `C# (.NET MVC)`, `JavaScript / HTML / CSS`, `React Native (Expo)`, `RESTful API`, `SQL / SQLite / SQL Server`
- **Tools, Deployment & Automated Testing:** `Docker`, `Git / GitHub Actions`, `Linux (Ubuntu basics)`, `Pytest`, `Playwright E2E`, `Node Test Runner`, `Postman & Swagger`
- **Application Security & Workflow:** `XSS Input Sanitization`, `Safe Excel/CSV Export Protection`, `Automated Secret & PII Leak Checks`, `Secure API Authentication`, `Agile / Scrum & Jira`
