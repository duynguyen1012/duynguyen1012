<div align="center">

# Nguyen Duc Duy

**Application / Software Development Intern** | Backend & Web: Python (FastAPI), JavaScript, RESTful API, SQLite & Docker · Foundations: Java, C# (.NET MVC) · **CMC University** (`09/2024 – 2027, expected`)

[![Portfolio & CV](https://img.shields.io/badge/🌐_Portfolio_%26_CV-duynguyen1012.github.io-2563EB?style=for-the-badge)](https://duynguyen1012.github.io/duynguyen1012/)
[![Python & FastAPI](https://img.shields.io/badge/Backend-Python_%26_FastAPI-0ea5e9?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/duynguyen1012/biometric-etl)
[![JavaScript Web App](https://img.shields.io/badge/Web_App-Modular_JavaScript-059669?style=for-the-badge&logo=javascript&logoColor=white)](https://github.com/duynguyen1012/vietnam-travel-planner)
[![Docker & GitHub Actions](https://img.shields.io/badge/CI_%26_Deploy-Docker_%26_GitHub_Actions-1E3A8A?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/duynguyen1012/biometric-etl)

**Contact:** [duyndpht@gmail.com](mailto:duyndpht@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ducduynguyen1012) · [Live Portfolio, Demos & Certificates](https://duynguyen1012.github.io/duynguyen1012/)

</div>

---

### Application Development Focus

- **Backend, APIs & Databases:** Building **Python (FastAPI)** backend services and scheduled data pipelines backed by **SQLite**, designing **RESTful APIs** with interactive **Swagger** documentation, packaging with **Docker**, and building modular **JavaScript** web apps — alongside coursework foundations in **Java**, **C# (.NET MVC)**, **React Native (Expo)**, and **SQL Server**.
- **Reliable Code, Safe Inputs & Automated Testing:** Checking and filtering user/API input data, escaping unsafe characters in web forms and **CSV / Excel** exports, keeping API keys in environment variables, and writing unit & browser tests (**Pytest**, **Node Test**, **Playwright**) executed automatically on **GitHub Actions**.

---

### Main & Practice Repositories

| Project | What It Does & Tech Stack | Reliability & Automated Checks | Quick Links |
| :--- | :--- | :--- | :--- |
| **[biometric-etl](https://github.com/duynguyen1012/biometric-etl)**<br/>*Backend & API Developer (Personal Project)*<br/>`11/2026 – 12/2026` | Scheduled **Python** service pulling wearable sleep, resting heart rate, and workout logs via **REST API**, computing 30-day reference baselines to filter sensor noise, flagging wrong watch modes or overlapping duplicate workouts, storing into a 4-table **SQLite** database without duplicate rows, and serving a **FastAPI + Chart.js** dashboard, `/api/anomalies` **Swagger** docs, **Docker** image, and JSON API for data integration. | • Automated **Pytest** unit & integration tests + `ruff` lint on **GitHub Actions**<br/>• Automatic retries on temporary network errors, pre-save data validation & integrity checks, environment-variable secret safety & 70-day sample data mode | [Live Dashboard](https://duynguyen1012.github.io/biometric-etl/) · [API Docs (Swagger)](https://duynguyen1012.github.io/biometric-etl/api.html) · [Design Docs](https://github.com/duynguyen1012/biometric-etl/blob/main/docs/SYSTEM_SPEC_AND_QA_STRATEGY.md) · [Tests](https://github.com/duynguyen1012/biometric-etl/tree/main/tests) |
| **[vietnam-travel-planner](https://github.com/duynguyen1012/vietnam-travel-planner)**<br/>*Web App Developer (Extended from Team Project)*<br/>`01/2026 – 12/2026` | Modular **JavaScript** web app across 6 destinations (`36` landmarks) with selective per-participant group expense splitting + instant pre-filled **VietQR** bank transfer codes, realistic Vietnam intercity transit estimation (*Limousine, Sleeper Bus, Flight/Ferry*), warnings for poorly timed stops (*weekend events, evening spots, midday heat*) with 1-click schedule auto-shift, **Leaflet** maps, live **Open-Meteo** weather, 5-currency conversion (`VND–KRW`), and offline viewing support. | • Automated **Node.js** calculation tests + **Playwright** browser tests (CRUD, undo, selective split & VietQR, transit auto-fix, mobile `390px` layout)<br/>• Special-character escaping on form inputs & safe **CSV / Excel** export | [Trip & Expense Planner](https://duynguyen1012.github.io/vietnam-travel-planner/planner.html) · [Destination Map](https://duynguyen1012.github.io/vietnam-travel-planner/) · [Browser Test Page](https://duynguyen1012.github.io/vietnam-travel-planner/qa-report.html) · [Feature Docs](https://github.com/duynguyen1012/vietnam-travel-planner/blob/main/docs/BA_SRS_AND_USER_STORIES.md) |
| **[food-manager-app](https://github.com/duynguyen1012/food-manager-app)** *(React Native Expo · SQLite)* | Offline-capable mobile inventory & menu app queueing local edits and syncing cleanly on reconnect. | • Duplicate-safe sync handling, stock price validation (`Min <= Max`), foreign-key delete checks & TypeScript CI check | [GitHub Repo](https://github.com/duynguyen1012/food-manager-app) |
| **[course-manager-app](https://github.com/duynguyen1012/course-manager-app)** *(React Native Expo · REST API)* | Mobile course catalog connected to a `categories -> courses` REST API with video preview playback. | • **Node.js** unit tests on price/duration bounds, foreign-key delete checks & `Loading / Empty / Error` UI states | [GitHub Repo](https://github.com/duynguyen1012/course-manager-app) |
| **[discord-multipurpose-bot](https://github.com/duynguyen1012/discord-multipurpose-bot)** *(Python · SQLite · aiohttp)* | Modular Python Discord bot with desktop control panel and API-key protected HTTP status endpoint. | • **Pytest** CI checks covering API authentication, malformed JSON handling, SQLite writes & scam-link filtering | [GitHub Repo](https://github.com/duynguyen1012/discord-multipurpose-bot) · [Test Cases](https://github.com/duynguyen1012/discord-multipurpose-bot/blob/main/docs/test_cases.md) |

---

### Technical Skills

- **Core Development (Project-Proven):** `Python (FastAPI)`, `JavaScript`, `HTML5 / CSS3`, `RESTful API (JSON)`, `SQLite`, `Responsive Mobile Web`, `Offline Viewing Support`
- **Development Foundations (Coursework):** `Java`, `C# (.NET MVC)`, `React Native (Expo)`, `SQL Server`
- **Tools, Deployment & Automated Testing:** `Git / GitHub Actions`, `Docker`, `Linux (Ubuntu basics)`, `Pytest`, `Playwright`, `Node Test Runner`, `Postman & Swagger`
- **Safe Data Handling & Workflow:** `Input Validation & Safe Form Escaping`, `Safe CSV / Excel Export`, `Environment Variables & API Key Safety`, `Agile / Scrum & Jira`
