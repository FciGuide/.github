# FCI Guide — Concept and Tools

> **FCI Guide is a Software Engineering course project** at the Faculty of Computers and Information, Damanhour University. It is a digital platform concept for helping students and faculty members access academic services and information.

## Project idea

FCI Guide brings together academic information, communication, student guidance, and administrative tools in one platform. The project is organized around a mobile application, a web dashboard, a core backend, and an AI service.

## The problem

- Academic information, materials, announcements, and opportunities can be scattered across different channels.
- Students may need support understanding course content and planning their academic journey.
- Managing users, departments, sections, courses, and announcements requires organized administrative tools.
- Building university timetables involves many constraints, including room, instructor, and student-group conflicts.

## The solution

- Provide a shared platform for academic information, course materials, announcements, and training opportunities.
- Offer an AI study assistant that uses course materials to support student questions through Retrieval-Augmented Generation (RAG).
- Provide academic and career guidance, including departments, tracks, and opportunities.
- Support administrative workflows for managing users, courses, departments, sections, and announcements.
- Help generate and optimize timetables using Constraint Satisfaction Problem (CSP) techniques and a Genetic Algorithm (GA), while accounting for scheduling constraints.

## Target audience

| Audience | Main benefits |
|---|---|
| Students | Access to academic information, course support, timetables, guidance, and training opportunities |
| Doctors and teaching assistants | Tools for academic communication, sharing course information, and managing availability |
| Administrators and faculty staff | Tools for managing users, departments, courses, sections, announcements, and timetable workflows |

## Architecture overview

The project is designed as a set of connected components. The mobile and web clients use the core backend for application services. The backend manages academic data and communicates with the AI service for AI-assisted functions.

```text
Mobile application ─┐
                    ├── Core backend ─── PostgreSQL database
Web dashboard ──────┘         │
                              └── AI service ─── Google Gemini API
```

## Tech stack and tools

| Area | Technologies and tools | Purpose |
|---|---|---|
| Mobile application | Flutter | Mobile experience for the platform |
| Web dashboard | JavaScript, React, Vite, Tailwind CSS | Administrative web interface |
| Core backend | Java, Spring Boot | Business logic and REST API |
| Database | PostgreSQL | Relational storage for academic and platform data |
| Authentication and security | JWT, role-based access | User authentication and access control |
| API documentation and testing | Swagger / OpenAPI, Postman | API exploration and endpoint testing |
| AI service | Python, FastAPI, Uvicorn, Pydantic | AI service and request handling |
| Generative AI | Google Gemini API | Language-model capabilities for AI features |
| Retrieval-Augmented Generation | RAG, embeddings, ChromaDB | Semantic retrieval from course materials to support grounded answers |
| Timetable scheduling | CSP, backtracking, MRV, forward checking, Genetic Algorithm | Scheduling and timetable optimization under constraints |
| Development and deployment | Git, GitHub, Docker, Docker Compose | Source control, collaboration, and running project services |
| Design and modeling | Figma, draw.io | Interface design and system diagrams |

## Main project features

- Academic departments, courses, sections, and user management.
- Announcements and training-opportunity management.
- AI assistance for questions related to course materials.
- Timetable creation and optimization with scheduling constraints.
- Role-based access for students, teaching staff, and administrators.
