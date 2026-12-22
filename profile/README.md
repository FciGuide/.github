# 🎓 FCI Guide — Smart University & Academic LMS Ecosystem

> **Faculty of Computers and Information (FCI) — Damanhour University**
> An enterprise, AI-powered smart campus and academic management ecosystem uniting **Students**, **Student Admins**, **Teaching Assistants**, **Faculty Doctors**, and the **Dean / Administration** in one real-time platform.

---

## 🏗️ Production Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend SPA (Port 5173)"]
        WEB["React 19 + Vite 8\nTailwind CSS v4 + Recharts\n3 Role Portals (5 RBAC Roles)"]
    end

    subgraph Core["Core Backend API (Port 8080)"]
        SB["Java 21 + Spring Boot 3.3.5\n13 Domain Modules + Spring Security 6\nJWT HS512 + Bucket4j + SSE Stream"]
    end

    subgraph AI["Optimization Microservice (Port 8000)"]
        PY["Python FastAPI + Uvicorn\nGoogle OR-Tools CP-SAT Solver\nExcel/CSV Fuzzy Importer\nPNG & Multi-Sheet XLSX Renderer"]
    end

    subgraph Data["Persistence & External AI"]
        PG[("PostgreSQL 16 + pgvector\nFlyway Migrations V1–V17")]
        GEM["Google Gemini API\nRAG Study Tutor, AI Exams\n& Opportunity Ingestion"]
    end

    WEB <-->|"REST JSON + SSE\n(/api/v1)"| SB
    SB <-->|"HTTP JSON / Multipart\n(X-API-Key)"| PY
    SB <-->|"JPA / Hibernate + Flyway"| PG
    PY <-->|"SQLAlchemy 2.0"| PG
    SB <-->|"HTTPS"| GEM
```

---

## 📦 Repositories

| Repository | Stack | Responsibility |
|---|---|---|
| **[`FciGuide_server`](https://github.com/FciGuide/FciGuide_server)** | Java 21, Spring Boot 3.3.5, PostgreSQL 16 (`pgvector`), Flyway V1–V17, JJWT, Bucket4j | Core modular monolith: Auth/RBAC, 143h Bylaws, Registration, Degree Audit, Attendance, Live 3D Campus Map, Course Chat, Materials & RAG Tutor, AI Exams, SSE Notifications, Dean Analytics |
| **[`FciGuide_AI`](https://github.com/FciGuide/FciGuide_AI)** | Python 3.11+, FastAPI, Google OR-Tools CP-SAT, SQLAlchemy, `openpyxl`, `matplotlib` | Exact two-stage CP-SAT timetable optimization engine, 6-rule constraint validator, Arabic/English Google Form Excel/CSV fuzzy importer, high-DPI PNG & styled Excel timetable exporters |
| **[`web`](https://github.com/FciGuide/web)** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Axios, Recharts, Lucide | Unified multi-role web application serving Admin/Dean (`/`), Faculty (`/faculty`), and Student (`/student`) portals with live SSE, 3D Satellite Campus Map, WhatsApp-style Chat, and `Ctrl+K` Global Search |
| **[`.github`](https://github.com/FciGuide/.github)** | Markdown, Gherkin BDD, Mermaid | Organization profile, architecture documentation, and comprehensive [`USE_CASES.md`](https://github.com/FciGuide/.github/blob/main/USE_CASES.md) BDD specifications |

---

## 👥 Feature Matrix by Role

| Production Module | `ADMIN` (Dean) | `DOCTOR` | `TA` | `STUDENT_ADMIN` | `STUDENT` |
|---|:---:|:---:|:---:|:---:|:---:|
| **Auth, JWT Rotation & RBAC** | Full | Full | Full | Full | Full |
| **Smart Timetable (CP-SAT, Excel Import, PNG/XLSX)** | Generate, Import, Publish, Export | Preferences, Personal View, Export | Preferences, Personal View, Export | Cohort View, Export | Cohort View, Export |
| **Live 3D Campus Map & Room Relocation (SSE)** | View & Relocate | View & Relocate | View & Relocate | Live View | Live View |
| **Course & Section Group Chat (SSE + Private Files)** | Monitor & Manage | Course/Sec Chat + Add/Remove | Section Chat + Add/Remove | Enrolled Channels | Enrolled Channels |
| **Smart Attendance (6-Digit PIN/QR & 25% حرمان)** | Analytics | Start Sessions & Track | Start Sessions & Track | Check-In & Alerts | Check-In & Alerts |
| **Materials Library & Past-Year Archive** | Instant Publish & Moderate | Instant Publish & Moderate | Instant Publish & Moderate | **Instant Publish** | Upload (Moderated) & Download |
| **RAG AI Study Tutor & AI/Manual Exams + Gradebook** | Full Oversight | Create Exams & Gradebook | Create Exams & Gradebook | AI Tutor & Take Exams | AI Tutor & Take Exams |
| **143h Degree Audit, What-If GPA, Registration & Bottlenecks** | Bylaws Oversight | View Courses | View Courses | Full Access | Full Access |
| **Roadmaps, Announcements, AI Opportunities & `Ctrl+K`** | Publish & Ingest AI | Publish Announcements | View & Search | View & Search | View & Search |
| **Dean Executive Printable Reports** | Full Printable Suite | — | — | — | — |

---

## ⚡ Quick Start (Full Local Stack)

```bash
# 1. Start PostgreSQL 16 (pgvector) & Spring Boot Backend (Port 8080)
cd FciGuide_server
cp .env.example .env
docker-compose up -d postgres
mvn clean spring-boot:run

# 2. Start Python OR-Tools CP-SAT Timetable Microservice (Port 8000)
cd FciGuide_AI/python-solver-engine
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn api_server:app --host 0.0.0.0 --port 8000

# 3. Start React 19 + Vite Web Application (Port 5173)
cd web
npm install
npm run dev
```

- **Web App**: `http://localhost:5173`
- **Spring Boot Swagger UI**: `http://localhost:8080/api/v1/swagger-ui.html`
- **Python Solver Swagger UI**: `http://localhost:8000/docs`
- **BDD Specifications**: See [`USE_CASES.md`](../USE_CASES.md)

---

## 👨‍💻 Contributors

- **Mohamed Ellakany** — Full-Stack & Backend Architect
- **Abdalrahman Sharaf** — Full-Stack & Systems Engineer
- **Ola Ahmed** — AI & Optimization Engineer

---

*Built with pride for the Faculty of Computers and Information — Damanhour University.*
