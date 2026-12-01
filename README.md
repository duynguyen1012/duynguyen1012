# Hi, I'm Nguyen Duc Duy 👋

**IT Student | Technical Business Analyst, QA Automation & Data Systems**

I bridge **business requirements, system design, and automated quality engineering**—turning complex, noisy real-world workflows into well-modeled databases, resilient APIs, tested pipelines, and clear KPI dashboards.

---

### 🎯 Core Engineering & Analytical Focus

- **📐 Requirements Analysis & System Flow Modeling**  
  Translating business rules and user journeys into structured specifications, relational **SQL / SQLite** schemas, **REST & MCP API contracts**, and visual **Mermaid** architecture & state-machine diagrams.
- **🧪 Test Automation, Data Quality & Edge-Case Engineering**  
  Building deterministic test suites (**Pytest**, `FastAPI TestClient`, `httpx.MockTransport`), strict schema & boundary validation (**Pydantic v2**), sensor-glitch denoising, idempotent `UPSERT` / offline-sync workflows, and automated **GitHub Actions CI/CD** gates (linting, coverage, PII/secret leak guards).
- **📊 KPI Visualization & Real-World API Integration**  
  Designing stakeholder-ready analytics dashboards (**FastAPI**, **Chart.js**, `WoW` / `MoM` & rolling baseline KPIs) and fault-tolerant integrations across wearables, cloud storage, mobile apps, and AI agents.

---

### 🚀 Featured Projects

| Project | Domain & Role Focus | Key BA, Architecture & QA Highlights | Tech Stack |
| :--- | :--- | :--- | :--- |
| **[biometric-etl](https://github.com/duynguyen1012/biometric-etl)**<br/>*[🌐 Live Demo](https://duynguyen1012.github.io/biometric-etl/)* • *[📐 BA/QA Spec](https://github.com/duynguyen1012/biometric-etl/blob/main/docs/SYSTEM_SPEC_AND_QA_STRATEGY.md)* | **Flagship #1** — End-to-End Biometric & Multi-Sport ETL, KPI Dashboard & AI MCP Server | • Full `FR/NFR` spec, SQLite `ERD`, `Sequence` & `RTM` traceability<br/>• **29 automated Pytest tests (`91%` cov, `≥90%` CI gate)** + PII/Secret Guard<br/>• Self-healing SQLite (`WAL`), CSV export, `--check-health` & `FastMCP` | `Python 3.11` `FastAPI` `FastMCP` `SQLite` `Pydantic` `Pytest` `Docker` |
| **[food-manager-app](https://github.com/duynguyen1012/food-manager-app)** | Cross-Platform Food Inventory & Offline-First Sync App | • Offline-first state machine (`SYNCED` ↔ `PENDING_*`) + auto-reconnect deduplication<br/>• Strict TypeScript CI + business-rule validation (FK guard, uniqueness, `Min ≤ Max`) | `TypeScript` `React Native` `Expo` `SQLite` `REST API` `CI` |
| **[course-manager-app](https://github.com/duynguyen1012/course-manager-app)** | E-Learning Course Catalog & Media Management App | • `1:N` relational API contract (`Categories` → `Courses`) with automated FK & boundary CI tests<br/>• Live thumbnail validation, native MP4 trailer streaming & full `Loading/Empty/Error` states | `JavaScript` `React Native` `Expo` `REST API` `Node Test` `CI` |
| **[discord-multipurpose-bot](https://github.com/duynguyen1012/discord-multipurpose-bot)** | Modular Community Automation, REST Stats API & AI Bot | • Plugin `Cog` architecture + `X-API-Key` telemetry endpoint + Desktop GUI controller<br/>• Automated `Pytest` CI + QA matrix ([`docs/test_cases.md`](https://github.com/duynguyen1012/discord-multipurpose-bot/blob/main/docs/test_cases.md)) covering auth & failure modes | `Python` `discord.py` `SQLite` `Pytest` `Gemini API` `CustomTkinter` |

---

### 🛠️ Methods, Tools & Technologies

- **BA & System Design:** Requirements Elicitation • User Stories & Acceptance Criteria • Mermaid Flow/Sequence/State Diagrams • Relational Data Modeling • REST & OpenAPI / MCP Contracts
- **QA & Reliability:** `Pytest` • API & Integration Testing • Boundary & Schema Validation (`Pydantic v2`) • Test Case Design • `Ruff` • `GitHub Actions CI/CD`
- **Languages & Frameworks:** `Python` • `SQL (SQLite)` • `TypeScript` • `JavaScript` • `FastAPI` • `React Native (Expo)` • `Chart.js` • `Docker`

---

📫 **Explore my flagship live analytics demo:** **[duynguyen1012.github.io/biometric-etl](https://duynguyen1012.github.io/biometric-etl/)**
