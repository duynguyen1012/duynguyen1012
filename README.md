<div align="center">

# Nguyen Duc Duy

**Software Engineering Intern** | Application Dev & AppSec · Python (FastAPI), Java, C# (.NET MVC), JavaScript, SQL & Docker · **CMC University** (`2024–2027`)

[![Portfolio & CV](https://img.shields.io/badge/🌐_Portfolio_%26_CV-duynguyen1012.github.io-2563EB?style=for-the-badge)](https://duynguyen1012.github.io/duynguyen1012/)
[![Playwright E2E](https://img.shields.io/badge/Playwright_E2E-12%2F12_PASS-2ea043?style=for-the-badge&logo=playwright&logoColor=white)](https://github.com/duynguyen1012/vietnam-travel-planner)
[![Pytest Suite](https://img.shields.io/badge/Pytest_CI-30%2F30_PASS_%7C_92%25_Cov-0ea5e9?style=for-the-badge&logo=pytest&logoColor=white)](https://github.com/duynguyen1012/biometric-etl)
[![Node Coverage](https://img.shields.io/badge/Node_Test-99.43%25_Coverage-059669?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/tests/plannerCore.test.mjs)
[![Secret Guard](https://img.shields.io/badge/CI_Secret_Guard-0_Leaks-7C3AED?style=for-the-badge)](https://github.com/duynguyen1012/biometric-etl/blob/main/.github/workflows/ci.yml)

**Contact:** [duyndpht@gmail.com](mailto:duyndpht@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ducduynguyen1012) · [Live Portfolio & Certs](https://duynguyen1012.github.io/duynguyen1012/)

</div>

---

### Application Engineering & Security Focus

- **Backend, API & Data Integrity:** Designing fault-tolerant **Python (FastAPI, Pydantic v2)** services on **SQLite WAL** (`UPSERT` idempotency, `readonly=True` readers, self-healing recovery via `PRAGMA quick_check`), shipping **OpenAPI docs**, a **GHCR Docker image** and **FastMCP Servers**, alongside modular **JavaScript ESM** Offline **PWAs**, **React Native (Expo)** apps and **C# (.NET MVC)** services.
- **Application Security & CI/CD Discipline:** Timing-safe Bearer auth (`hmac.compare_digest`), defenses against **Stored DOM XSS** and **CSV Formula Injection**, PII/API-key leak guards and HTTP `408/429/5xx` retry backoff - each locked in by self-written **Pytest**, **Playwright E2E** (desktop & `390px` mobile) and **Node Test** suites enforced by `>= 90%` coverage gates in GitHub Actions.

---

### Flagship & Practice Repositories

| Project | Engineering & Architecture | Verified Security & QA Proof | Quick Links |
| :--- | :--- | :--- | :--- |
| **[biometric-etl](https://github.com/duynguyen1012/biometric-etl)**<br/>*Backend & System Developer* | ETL pipeline syncing wearable sleep, RHR & workouts via REST API into a **4-table SQLite WAL** warehouse (`UPSERT`), serving a **FastAPI + Chart.js** dashboard, **OpenAPI docs**, **GHCR Docker image**, and **FastMCP Server** (`5` tools, `2` resources, `2` prompts). | • **30/30 Pytest PASS** (**`92%` coverage**, `--cov-fail-under=90`) + `0` Ruff warnings<br/>• Activity/Biometric **Anomaly Guard**, CI Secret/PII leak guard, `athlete_id` URL redaction, HTTP `408/429/5xx` backoff, `PRAGMA quick_check` recovery & 70d mock E2E | [Live Dashboard](https://duynguyen1012.github.io/biometric-etl/) · [OpenAPI Docs](https://duynguyen1012.github.io/biometric-etl/api.html) · [ERD & QA Spec](https://github.com/duynguyen1012/biometric-etl/blob/main/docs/SYSTEM_SPEC_AND_QA_STRATEGY.md) · [Tests](https://github.com/duynguyen1012/biometric-etl/tree/main/tests) |
| **[vietnam-travel-planner](https://github.com/duynguyen1012/vietnam-travel-planner)**<br/>*Web Application Developer* | Offline **PWA** across 6 destinations (`36` landmarks) with **Leaflet** Haversine distance routing (`km`), **Open-Meteo** live weather, 5-currency conversion (`VND–KRW`), `<60m` conflict alerts & zero-drift **Splitwise** settlement. | • **24/24 Unit/Static PASS** (**`99.43%` line / `98.41%` func**) + **12/12 Playwright E2E PASS**<br/>• Stored DOM XSS & CSV Formula Injection tests, `22/22` browser QA Runner, **8 Jira Bug Reports (RCA)** & SRS/RTM (`US-01..07`, `BR-01..19`) | [Live Web](https://duynguyen1012.github.io/vietnam-travel-planner/) · [QA Runner](https://duynguyen1012.github.io/vietnam-travel-planner/qa-report.html) · [8 Bug Reports](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/QA_TEST_PLAN_AND_BUG_REPORTS.md) · [SRS](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/BA_SRS_AND_USER_STORIES.md) |
| **[food-manager-app](https://github.com/duynguyen1012/food-manager-app)** *(React Native Expo · SQLite)* | Offline-first inventory & menu app queueing mutations (`SYNCED / PENDING_*`) and reconciling on reconnect. | • Reconnect ID deduplication, stock boundary rules (`Min Price <= Max Price`), foreign-key delete guards & CI typecheck | [GitHub Repo](https://github.com/duynguyen1012/food-manager-app) |
| **[course-manager-app](https://github.com/duynguyen1012/course-manager-app)** *(React Native Expo · REST API)* | Mobile course catalog connected to a `categories -> courses` REST API with MP4 trailer playback. | • **3/3 Node unit tests PASS** on price/duration bounds & `1:N` foreign-key delete guard + `Loading / Empty / Error` UI states | [GitHub Repo](https://github.com/duynguyen1012/course-manager-app) |
| **[discord-multipurpose-bot](https://github.com/duynguyen1012/discord-multipurpose-bot)** *(Python · SQLite · aiohttp)* | Modular Discord bot with CustomTkinter control panel and `X-API-Key` protected HTTP telemetry endpoint. | • Pytest CI suite (`5` checks) covering `401/403/400` API auth & malformed JSON boundaries, SQLite XP writes & anti-scam regex | [GitHub Repo](https://github.com/duynguyen1012/discord-multipurpose-bot) · [Test Cases](https://github.com/duynguyen1012/discord-multipurpose-bot/blob/main/docs/test_cases.md) |

---

### Core Stack

- **Languages & Frameworks:** `Python (FastAPI, Pydantic v2)`, `JavaScript (ESM)`, `Java`, `React Native (Expo)`, `C# (.NET MVC)`, `HTML5 / CSS3`, `SQL (SQLite WAL, SQL Server)`
- **AppSec & Automated Testing:** `HMAC Constant-Time Auth`, `DOM XSS & CSV Injection Defense`, `CI Secret/PII Guard`, `Pytest`, `Playwright E2E`, `Node Test Runner`, `Postman`, `ISTQB (EP, BVA, Decision Table)`, `Jira Bug Reports & RCA`
- **Systems, Process & AI:** `FastMCP Server`, `Git / GitHub Actions CI`, `Docker`, `Linux (Ubuntu)`, `SRS / Gherkin / Mermaid (ERD, Sequence) / RTM`
