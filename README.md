# Hi, I'm Nguyen Duc Duy

IT student in Vietnam focusing on **Software Testing / QA (Manual & Automation)** and **IT Business Analysis**.

I like turning vague feature ideas into clear requirements, digging into boundary cases before they become bugs, and writing automated checks that catch regressions early. Most of the projects pinned below started as simple apps or scripts that I rebuilt, documented properly, and covered with automated CI tests.

- **Portfolio & Bilingual CV Website:** [duynguyen1012.github.io/duynguyen1012](https://duynguyen1012.github.io/duynguyen1012/)
- **Contact:** [duyndpht@gmail.com](mailto:duyndpht@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ducduynguyen1012)

---

### What I Focus On

**1. Software Testing & QA (Primary Goal)**
- Designing test cases using Equivalence Partitioning, Boundary Value Analysis, Decision Tables, and State Transitions.
- Checking common failure paths and security edge cases (stored DOM XSS, Excel CSV formula injection, malformed JSON/API inputs, empty/error UI states).
- Writing automated tests with **Playwright** (Chromium E2E), **Pytest** (API & data pipeline tests with `>= 90%` coverage gates), Node's built-in test runner, and GitHub Actions CI, plus logging defects with clear steps to reproduce and root cause notes.

**2. IT Business Analysis (Secondary Goal)**
- Writing readable **SRS** specs, **User Stories** with Gherkin (`Given / When / Then`) acceptance criteria, and `As-Is` -> `To-Be` workflow notes.
- Modeling systems with **Mermaid** (`ERD`, `Sequence`, `State`, `Flowchart`), defining explicit REST/SQLite/JSON data contracts, and maintaining traceability matrices (`RTM`).

---

### Selected Projects

| Project | What It Does | Testing & BA Work Included | Links |
| :--- | :--- | :--- | :--- |
| **biometric-etl** | Python ETL pipeline syncing smartwatch sleep, resting heart rate, and workouts into SQLite, served via a FastAPI dashboard and an MCP server. | • 29 Pytest tests (91% coverage, >=90% CI gate), sensor outlier filtering, SQLite WAL self-healing checks<br/>• Full SRS, SQLite ERD, API sequence diagram & RTM | [Repo](https://github.com/duynguyen1012/biometric-etl) · [Live Demo](https://duynguyen1012.github.io/biometric-etl/) · [SRS & QA](https://github.com/duynguyen1012/biometric-etl/blob/main/docs/SYSTEM_SPEC_AND_QA_STRATEGY.md) |
| **vietnam-travel-planner** | Travel planner web app (PWA) with a Leaflet map, Open-Meteo weather, multi-currency switcher (`VND..KRW`), and Splitwise-style group expense settlement. | • 24 unit/static tests (99.43% line cov) + 12 Playwright Chromium E2E tests + 22 in-browser checks + 8 Jira-style Bug Reports<br/>• `As-Is -> To-Be` BA SRS (`BR-01..19`, Gherkin, RTM) | [Repo](https://github.com/duynguyen1012/vietnam-travel-planner) · [Live App](https://duynguyen1012.github.io/vietnam-travel-planner/) · [QA Hub](https://duynguyen1012.github.io/vietnam-travel-planner/qa-report.html) · [Bugs](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/QA_TEST_PLAN_AND_BUG_REPORTS.md) |
| **food-manager-app** | React Native + SQLite inventory app designed to keep working offline (`SYNCED` / `PENDING` queue) and reconcile cleanly on reconnect. | • Sync state-machine checks, reconnect deduplication, stock boundary rules (`Min <= Max`), foreign-key guards | [Repo](https://github.com/duynguyen1012/food-manager-app) |
| **course-manager-app** | React Native course & media catalog backed by a `Categories -> Courses` REST API. | • API contract & foreign-key CI checks plus `Loading / Empty / Error` UI state coverage | [Repo](https://github.com/duynguyen1012/course-manager-app) |
| **discord-multipurpose-bot** | Modular Discord bot paired with a desktop panel and a protected `aiohttp` status endpoint. | • Pytest CI suite (`5` checks) and documented test cases covering `X-API-Key` auth boundaries, malformed JSON (`400`), SQLite XP state & scam regex | [Repo](https://github.com/duynguyen1012/discord-multipurpose-bot) · [Test Cases](https://github.com/duynguyen1012/discord-multipurpose-bot/blob/main/docs/test_cases.md) |

---

### Tools & Tech Stack

- **QA & Testing:** Manual Test Case Design (`EP`, `BVA`, `Decision Table`, `State Transition`), Defect Reporting & RCA, **Playwright**, **Pytest**, **Node Test**, SQL / API Verification, GitHub Actions CI
- **BA & Modeling:** SRS / BRD, Gherkin (`Given / When / Then`), **Mermaid** (`ERD`, `Sequence`, `Flowchart`, `State`), Data Contracts, Traceability Matrix (`RTM`)
- **Development:** `Python`, `SQL (SQLite)`, `JavaScript / TypeScript`, `HTML / CSS`, `FastAPI`, `Chart.js`, `Leaflet`, `Git`

Live pages to try in the browser: [CV & Portfolio Hub](https://duynguyen1012.github.io/duynguyen1012/) · [Biometric Dashboard](https://duynguyen1012.github.io/biometric-etl/) · [Vietnam Travel Planner](https://duynguyen1012.github.io/vietnam-travel-planner/) · [Live QA Runner](https://duynguyen1012.github.io/vietnam-travel-planner/qa-report.html)
