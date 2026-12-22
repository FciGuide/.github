# 🎓 FCI Guide — Damanhour University

**FCI Guide** is a production-grade smart university and academic LMS ecosystem engineered for the **Faculty of Computers and Information (FCI) at Damanhour University**. It unites **Admins/Dean**, **Doctors**, **Teaching Assistants (TAs)**, **Student Admins**, and **Students** through a real-time web platform backed by **Java 21 / Spring Boot 3.3.5**, **PostgreSQL 16 (`pgvector`) + Flyway V1–V17**, **Python FastAPI + Google OR-Tools CP-SAT**, and **React 19 + Vite + Tailwind CSS v4**.

> 📋 Looking for end-to-end functional specifications? Read our complete Gherkin BDD suite in **[`USE_CASES.md`](./USE_CASES.md)**.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Frontend["Web Portal — React 19 + Vite 8 + Tailwind CSS v4 (Port 5173)"]
        ADMIN_UI["Admin / Dean Portal (/)"]
        FAC_UI["Faculty Portal — Doctor & TA (/faculty)"]
        STU_UI["Student & Student Admin Portal (/student)"]
    end

    subgraph Backend["FciGuide_server — Java 21 + Spring Boot 3.3.5 (Port 8080 /api/v1)"]
        SEC["Spring Security 6 + JWT HS512 + Bucket4j"]
        MODS["13 Domain Modules\nAuth • User • Academic • Timetable • Attendance\nCampusMap • Chat • Materials/RAG • Exams\nAnnouncements • Opportunities • Roadmaps • Search • Admin"]
        SSE["Server-Sent Events (SSE)\nMAP_ROOM_UPDATE • CHAT_MESSAGE • Notifications"]
    end

    subgraph Solver["FciGuide_AI — Python FastAPI + OR-Tools CP-SAT (Port 8000)"]
        CPSAT["Two-Stage Exact CP-SAT Solver\n6-Rule Policy Validator"]
        IMP["Arabic/English Google Form\nExcel & CSV Fuzzy Importer"]
        EXP["High-DPI PNG & Multi-Sheet\nStyled Excel Renderer"]
    end

    subgraph Infra["Database & AI Services"]
        DB[("PostgreSQL 16 + pgvector\nFlyway Migrations V1–V17")]
        GEMINI["Google Gemini API\nRAG Study Tutor • AI Exam Gen • Track Ingestion"]
    end

    Frontend <-->|"REST + SSE"| Backend
    Backend <-->|"HTTP JSON / Multipart"| Solver
    Backend <-->|"JPA / Hibernate"| DB
    Solver <-->|"SQLAlchemy 2.0"| DB
    Backend <-->|"HTTPS"| GEMINI
```

---

## 📦 Repository Index

| Repository | Technology Stack | Core Responsibilities |
|---|---|---|
| **[`FciGuide_server`](https://github.com/FciGuide/FciGuide_server)** | Java 21, Spring Boot 3.3.5, PostgreSQL 16 (`pgvector`), Flyway V1–V17, Spring Security 6, JJWT 0.12.6, Bucket4j, SpringDoc OpenAPI | Core modular monolith API (`/api/v1`), RBAC for 5 roles, 143h FCI Damanhour bylaws & registration engine, RAG study tutor, AI/manual exam engine, live 3D map, WhatsApp-style chat, PIN/QR attendance & 25% denial tracking, SSE notifications, Dean reports |
| **[`FciGuide_AI`](https://github.com/FciGuide/FciGuide_AI)** | Python 3.11+, FastAPI, Uvicorn, Google OR-Tools CP-SAT, SQLAlchemy 2.0, `openpyxl`, `matplotlib` | Exact two-stage CP-SAT timetable solver, alternating 3-day cohort policy engine, 6-rule constraint validator, Arabic/English Google Form Excel/CSV fuzzy importer, PNG & Excel timetable renderers |
| **[`web`](https://github.com/FciGuide/web)** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Axios, Recharts, Lucide React, React Hot Toast | Responsive SPA with dedicated Admin, Faculty, and Student portals, live Google Maps Satellite 3D campus map, real-time course chat, What-If GPA simulator, `Ctrl+K` global command search, and printable Dean executive reports |
| **[`.github`](https://github.com/FciGuide/.github)** | Markdown, Gherkin BDD, Mermaid | Organization profile (`profile/README.md`), system overview (`readme.md`), and Gherkin BDD specifications (`USE_CASES.md`) |

---

## 👥 Feature Matrix by Role

| Capability | `ADMIN` (Dean) | `DOCTOR` | `TA` | `STUDENT_ADMIN` | `STUDENT` |
|---|:---:|:---:|:---:|:---:|:---:|
| Multi-Identifier Login, JWT Rotation & Password Revocation | ✅ | ✅ | ✅ | ✅ | ✅ |
| CP-SAT Timetable Generation, Excel Import & Publishing | ✅ | Preferences & Export | Preferences & Export | View & Export | View & Export |
| Live 3D Campus Map (13 Halls/Labs) & Real-Time Relocation | ✅ View & Move | ✅ View & Move | ✅ View & Move | ✅ Live View | ✅ Live View |
| Course & Section Chat (Strict Isolation + Private Uploads) | ✅ Manage | ✅ + Add/Remove | ✅ + Add/Remove | ✅ Enrolled | ✅ Enrolled |
| Smart Attendance (6-Digit PIN/QR) & 25% Denial (حرمان) | ✅ Analytics | ✅ Run Sessions | ✅ Run Sessions | ✅ Check-In | ✅ Check-In |
| Learning Materials & Past-Year Archive | ✅ Instant Publish | ✅ Instant Publish | ✅ Instant Publish | ✅ **Instant Publish** | 📤 Moderated Upload |
| RAG AI Study Tutor & AI/Manual Exams + Gradebook | ✅ Oversight | ✅ Author & Grade | ✅ Author & Grade | ✅ Study & Take | ✅ Study & Take |
| 143h Degree Audit, What-If GPA, Registration & Bottlenecks | ✅ Oversight | — | — | ✅ Full Access | ✅ Full Access |
| Roadmaps, Announcements, AI Opportunities (DEPI/ITI/NTI/MOE) | ✅ Publish & Ingest | ✅ Announcements | ✅ View | ✅ View | ✅ View |
| Global Command Search (`Ctrl+K`) & Notification Bell (SSE) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dean Executive Printable Reports | ✅ | — | — | — | — |

---

## 🚀 Quick Start

### Prerequisites
- **Java 21 LTS** & **Maven 3.9+**
- **Docker & Docker Compose** (for PostgreSQL 16 `pgvector`)
- **Python 3.11+**
- **Node.js 20+**

### 1. Database & Core Backend (`FciGuide_server` — Port 8080)
```bash
git clone https://github.com/FciGuide/FciGuide_server.git
cd FciGuide_server
cp .env.example .env
docker-compose up -d postgres
mvn clean spring-boot:run
```
- API Base URL: `http://localhost:8080/api/v1`
- Swagger UI: `http://localhost:8080/api/v1/swagger-ui.html`

### 2. Python CP-SAT Timetable Microservice (`FciGuide_AI` — Port 8000)
```bash
git clone https://github.com/FciGuide/FciGuide_AI.git
cd FciGuide_AI/python-solver-engine
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn api_server:app --host 0.0.0.0 --port 8000
```
- FastAPI Docs: `http://localhost:8000/docs`

### 3. React 19 Web Application (`web` — Port 5173)
```bash
git clone https://github.com/FciGuide/web.git
cd web
npm install
npm run dev
```
- Web Portal: `http://localhost:5173` (automatically proxies `/api/v1` to port `8080`)

---

## 👨‍💻 Contributors

- **Mohamed Ellakany** — Full-Stack & Backend Developer
- **Abdalrahman Sharaf** — Full-Stack & Systems Developer
- **Ola Ahmed** — AI & Optimization Engineer

---

## 📄 License

Developed for the **Faculty of Computers and Information — Damanhour University**.
