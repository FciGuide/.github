# FCI Guide — Gherkin BDD Use Cases & Production Specifications

> **Faculty of Computers and Information (FCI) — Damanhour University**
> Complete Behavior-Driven Development (BDD) specification covering all **5 RBAC Roles** (`ADMIN / Dean`, `DOCTOR`, `TA`, `STUDENT`, `STUDENT_ADMIN`) and all **8 Production Modules** on the real FCI Guide stack (**Java 21 / Spring Boot 3.3.5 + PostgreSQL 16 pgvector + Flyway V1–V17 + Python FastAPI OR-Tools CP-SAT + React 19 / Vite / Tailwind CSS v4**).

---

## Table of Contents

1. [Feature 1: Authentication & Role-Based Access Control (RBAC)](#feature-1-authentication--role-based-access-control-rbac)
2. [Feature 2: Smart Timetable Generation, Google Form Excel Import, Publishing & PNG/Excel Exports](#feature-2-smart-timetable-generation-google-form-excel-import-publishing--pngexcel-exports)
3. [Feature 3: Live 3D Campus Map & Real-Time Room Relocation](#feature-3-live-3d-campus-map--real-time-room-relocation)
4. [Feature 4: WhatsApp-Style Course & Section Group Chat](#feature-4-whatsapp-style-course--section-group-chat)
5. [Feature 5: Smart Attendance & 25% Absence Denial (حرمان) Tracking](#feature-5-smart-attendance--25-absence-denial-حرمان-tracking)
6. [Feature 6: Learning Materials, Past-Year Archive, RAG AI Study Tutor & AI/Manual Question Bank Exams](#feature-6-learning-materials-past-year-archive-rag-ai-study-tutor--aimanual-question-bank-exams)
7. [Feature 7: Degree Audit (143h FCI Damanhour Bylaws), What-If GPA Simulator, Course Registration & AI Academic Advisor](#feature-7-degree-audit-143h-fci-damanhour-bylaws-what-if-gpa-simulator-course-registration--ai-academic-advisor)
8. [Feature 8: Career Roadmaps, Announcements, AI Career Opportunities, Global Command Search, Notification Bell & Dean Executive Reports](#feature-8-career-roadmaps-announcements-ai-career-opportunities-global-command-search-notification-bell--dean-executive-reports)

---

## Feature 1: Authentication & Role-Based Access Control (RBAC)

```gherkin
Feature: Authentication & Role-Based Access Control
  As a university stakeholder (Admin/Dean, Doctor, TA, Student, or Student Admin)
  I want to authenticate securely using my university identifier and receive role-scoped access
  So that academic data, faculty operations, and administrative actions are strictly protected

  Background:
    Given the Spring Boot API is running at "/api/v1"
    And the PostgreSQL 16 database has applied Flyway migrations V1 through V17
    And the following 5 RBAC roles are enforced across API and React Router portals:
      | Role          | Default Portal Route | Primary Responsibilities                                         |
      | ADMIN         | /                    | Dean & faculty administration, timetable publishing, user mgmt   |
      | DOCTOR        | /faculty             | Lectures, exams, attendance, materials, course chat, preferences |
      | TA            | /faculty             | Lab sections, attendance, materials, section chat, preferences   |
      | STUDENT       | /student             | Schedule, registration, degree audit, AI hub, chat, attendance   |
      | STUDENT_ADMIN | /student             | Student portal + instant publish privileges in Materials Library |

  Scenario Outline: Multi-identifier login and role-based portal routing
    Given a registered active user with role "<role>" and identifier "<identifier>"
    When the user submits POST "/api/v1/auth/login" with "<identifier>" and valid password
    Then the server responds with HTTP 200 OK
    And returns an HS512-signed JWT access token valid for 15 minutes
    And returns a 7-day refresh token whose SHA-256 hash is persisted in PostgreSQL
    And the React web client routes the user to "<portal_route>"

    Examples:
      | role          | identifier             | portal_route |
      | ADMIN         | dean@fci.dmu.edu.eg    | /            |
      | DOCTOR        | DR-CS-101              | /faculty     |
      | TA            | TA-CS-204              | /faculty     |
      | STUDENT       | 202300145              | /student     |
      | STUDENT_ADMIN | 30201011800123         | /student     |

  Scenario: Automatic access token renewal with refresh token rotation
    Given an authenticated user whose 15-minute JWT access token has expired
    When the Axios interceptor submits POST "/api/v1/auth/refresh" with the active refresh token
    Then the server validates the SHA-256 hash in the database
    And revokes the consumed refresh token immediately
    And issues a new access token and a newly rotated refresh token
    And the interrupted API request retries seamlessly without logging the user out

  Scenario: Password change revokes all active refresh tokens across devices
    Given a logged-in user with active refresh tokens on both desktop and mobile browsers
    When the user changes their password via POST "/api/v1/auth/change-password"
    Then the server updates the BCrypt password hash
    And revokes all existing refresh tokens belonging to that user
    And any subsequent refresh attempt using an old token fails with HTTP 401 Unauthorized

  Scenario: Strict RBAC enforcement blocks unauthorized cross-portal endpoints
    Given a user authenticated with role "STUDENT"
    When the student sends POST "/api/v1/timetable/generate" or GET "/api/v1/admin/dashboard/stats"
    Then Spring Security "@PreAuthorize" rejects the request with HTTP 403 Forbidden
    And the React "ProtectedRoute" redirects direct URL navigation to "/student"

  Scenario: Brute-force protection via Bucket4j rate limiting
    Given an unauthenticated client repeatedly submitting invalid credentials to POST "/api/v1/auth/login"
    When the client exceeds the configured Bucket4j token bucket threshold
    Then the server responds with HTTP 429 Too Many Requests until the refill window elapses
```

---

## Feature 2: Smart Timetable Generation, Google Form Excel Import, Publishing & PNG/Excel Exports

```gherkin
Feature: Smart Timetable Generation, Google Form Excel Import, Publishing & PNG/Excel Exports
  As an Academic Administrator (ADMIN / Dean), Doctor, TA, or Student
  I want conflict-free timetables generated from instructor preferences with visual exports
  So that every cohort, hall, lab, doctor, and TA receives an optimized, clash-free schedule

  Background:
    Given the Python FastAPI OR-Tools CP-SAT microservice is running on port 8000
    And FCI Damanhour alternating 3-day cohort policies are active:
      | Cohort Levels | Attendance Days                 |
      | Level 1 & 3   | Saturday, Monday, Wednesday     |
      | Level 2 & 4   | Sunday, Tuesday, Thursday       |
    And academic rank weights are configured (Professor=100, Assoc=80, Asst/Lecturer=60, Asst Lecturer=40, TA=20)

  Scenario: Admin imports Arabic/English Google Form Excel preferences with fuzzy matching
    Given an authenticated "ADMIN" on the Timetable Management page
    And an exported Google Form ".xlsx" spreadsheet containing Arabic and English doctor/TA names, course codes, preferred days, impossible days, and preferred 2-hour periods
    When the Admin uploads the Excel file to POST "/api/v1/timetable/preferences/import-excel"
    Then the backend forwards the file to the Python solver's fuzzy-matching importer
    And Arabic/English names and course codes are normalized and matched to faculty records
    And parsed preferences are persisted in PostgreSQL with a detailed match summary report

  Scenario: Doctor or TA submits personal availability and teaching preferences directly
    Given an authenticated "DOCTOR" or "TA" on "/faculty/preferences"
    When the instructor selects preferred days, impossible days, max days per week, and preferred time slots
    And submits the preference form
    Then the preferences are saved in PostgreSQL and locked into the next solver run

  Scenario: Admin triggers exact two-stage OR-Tools CP-SAT timetable generation
    Given all active courses, section groups, 13 campus rooms, and instructor preferences are loaded for the semester
    When the "ADMIN" triggers POST "/api/v1/timetable/generate"
    Then Spring Boot invokes the Python FastAPI endpoint POST "/api/v1/solver/generate"
    And the CP-SAT solver executes Stage 1 (conflict-free time-slot scheduling & dead-hour gap minimization) and Stage 2 (exact room & instructor assignment)
    And the independent 6-rule constraint checker verifies zero room collisions, zero instructor clashes, zero cohort/section clashes, capacity compliance, and 3-day cohort partitioning
    And the generated draft run is saved with compactness metrics and soft-constraint scores

  Scenario: Admin publishes draft timetable and generates individual Doctor/TA schedules
    Given a validated draft timetable run exists for the active semester
    When the "ADMIN" clicks "Publish Timetable" (POST "/api/v1/timetable/runs/{runId}/publish")
    Then the draft slots become the active published schedule in PostgreSQL
    And every "DOCTOR" and "TA" immediately sees their personal teaching timetable on "/faculty"
    And every "STUDENT" immediately sees their cohort and section schedule on "/student/timetable"

  Scenario: High-DPI PNG and multi-sheet styled Excel timetable exports
    Given a published timetable exists for the current semester
    When an "ADMIN", "DOCTOR", "TA", or "STUDENT" requests a PNG or Excel export for a Master, Cohort, or Individual Instructor view
    Then the Python renderer generates a high-DPI formatted PNG image via "/api/v1/views/render-png"
    Or generates a multi-sheet styled ".xlsx" workbook via "/api/v1/views/render-xlsx"
    And the browser downloads the ready-to-print file directly
```

---

## Feature 3: Live 3D Campus Map & Real-Time Room Relocation

```gherkin
Feature: Live 3D Campus Map & Real-Time Room Relocation
  As a Student, Doctor, TA, or Admin on campus
  I want to inspect live hall/lab occupancy on a 3D satellite campus map and relocate sessions in real time
  So that everyone instantly knows which lecture or lab is active and where emergency room moves occur

  Background:
    Given the FCI Damanhour campus contains 13 mapped lecture halls and computer labs with coordinates and capacities
    And the Live 3D Campus Map page integrates Google Maps Satellite view with live occupancy overlays
    And clients subscribe to the Server-Sent Events (SSE) stream at "/api/v1/notifications/stream"

  Scenario: Viewing real-time hall and lab occupancy across all 13 rooms
    Given an authenticated user opens the Live 3D Campus Map ("/campus-map", "/faculty/campus-map", or "/student/campus-map")
    When the page fetches GET "/api/v1/campus-map/live"
    Then each of the 13 halls and labs displays its current status ("OCCUPIED" or "AVAILABLE")
    And occupied rooms show the active course title, instructor name, section/cohort, and remaining time
    And clicking a room pin highlights its capacity, equipment type (Hall vs. Lab), and upcoming sessions

  Scenario: Doctor or Admin relocates an active lecture/lab with conflict validation
    Given an authenticated "DOCTOR" or "ADMIN" needs to move an active session from "Hall 2" to "Hall 4"
    When they submit a relocation request via POST "/api/v1/campus-map/relocate"
    Then the server checks whether "Hall 4" has any overlapping active or scheduled session and verifies room capacity
    And if "Hall 4" is free, the server commits the relocation to PostgreSQL
    And broadcasts a real-time SSE event of type "MAP_ROOM_UPDATE" to all connected clients
    And every open 3D Campus Map updates "Hall 2" to "AVAILABLE" and "Hall 4" to "OCCUPIED" without a page reload

  Scenario: Conflict validation blocks relocation into an occupied or undersized room
    Given "Lab 3" is currently occupied by another active lab session
    When a "DOCTOR" or "TA" attempts to relocate their session into "Lab 3"
    Then the backend rejects the request with HTTP 409 Conflict and a descriptive collision message
    And no "MAP_ROOM_UPDATE" SSE event is emitted
```

---

## Feature 4: WhatsApp-Style Course & Section Group Chat

```gherkin
Feature: WhatsApp-Style Course & Section Group Chat
  As an enrolled Student, Doctor, TA, or Admin
  I want isolated course and section chat channels with instant messaging and private file sharing
  So that academic discussions stay organized per course/section without cross-section noise or unauthorized access

  Background:
    Given course-wide channels (Lectures) and section-specific channels (Labs) are provisioned from enrollments and timetable assignments
    And each user is connected to the targeted SSE notification stream

  Scenario: Strict enrollment and section isolation for students
    Given a "STUDENT" enrolled in "CS201" assigned to "SEC-02"
    When the student opens Course Chat ("/student/chat") and calls GET "/api/v1/chat/channels"
    Then the student sees only the "CS201" lecture channel and the "CS201 - SEC-02" section channel
    And the student cannot read messages or post to "CS201 - SEC-01" or any unenrolled course channel (HTTP 403 Forbidden)

  Scenario: Real-time targeted SSE message delivery
    Given a "DOCTOR", "TA", and enrolled "STUDENT" members are viewing the "CS201" channel
    When the "DOCTOR" sends a text message via POST "/api/v1/chat/channels/{channelId}/messages"
    Then the message is persisted in PostgreSQL
    And the backend pushes a targeted SSE "CHAT_MESSAGE" event strictly to authorized members of that channel
    And all active participants see the message appear instantly in the WhatsApp-style thread

  Scenario: Doctor or TA manually adds or removes a member in their channel
    Given an authenticated "DOCTOR" or "TA" managing a channel for their assigned course or section
    When they add an auditing student or remove a disruptive member via the channel member override endpoints
    Then the override is saved in the "chat_member_overrides" table
    And the added user immediately gains access (or the removed user immediately loses access) to that channel

  Scenario: Private per-channel file and image uploads
    Given an authorized channel member attaches a PDF sheet, code snippet, or whiteboard image (up to 20MB)
    When they upload the attachment to POST "/api/v1/chat/channels/{channelId}/messages"
    Then the file is stored in private per-channel storage on the server
    And downloading the attachment requires valid JWT authentication and verified membership in that exact channel
    And unauthorized users requesting the attachment URL receive HTTP 403 Forbidden
```

---

## Feature 5: Smart Attendance & 25% Absence Denial (حرمان) Tracking

```gherkin
Feature: Smart Attendance & 25% Absence Denial (حرمان) Tracking
  As a Doctor, TA, Student, or Dean
  I want timed PIN/QR attendance sessions with automatic 25% absence threshold tracking
  So that attendance is tamper-resistant and students at risk of exam denial (حرمان) are flagged early

  Background:
    Given FCI Damanhour academic regulations enforce a maximum 25% absence limit per course before exam denial (حرمان)

  Scenario: Doctor or TA opens a timed 6-digit PIN and QR attendance session
    Given an authenticated "DOCTOR" or "TA" on "/faculty/attendance"
    When they start an attendance session for "CS301 - Lecture 5" with a 10-minute expiration window
    Then the server generates a unique cryptographically random 6-digit PIN and corresponding QR payload
    And persists the active session with its exact expiry timestamp in PostgreSQL
    And displays the live PIN, scannable QR code, and real-time check-in counter on screen

  Scenario: Enrolled student checks in before session expiration
    Given an active attendance session for "CS301" with PIN "482915"
    And an enrolled "STUDENT" on "/student/attendance"
    When the student enters PIN "482915" (or scans the QR code) before the timer expires
    Then the server verifies enrollment, active session window, and prevents duplicate check-ins
    And records the student as "PRESENT" with a UTC timestamp
    And the instructor's live check-in list increments immediately

  Scenario: Expired PIN or duplicate check-in is rejected
    Given the attendance session timer has elapsed
    When a "STUDENT" submits the expired PIN
    Then the backend rejects the check-in with HTTP 400 Bad Request ("Attendance session has expired")

  Scenario: Automatic 25% absence denial (حرمان) calculation and warning badges
    Given a "STUDENT" has missed 4 out of 12 recorded sessions (33.3% absence rate) in "CS301"
    When the student views "/student/attendance" or the instructor/Dean reviews attendance analytics
    Then the system calculates the exact absence percentage per course
    And renders a high-visibility red "حرمان / Denial Risk (>=25%)" warning badge for "CS301"
    And courses between 15% and 24.9% display an amber "Warning" badge while courses below 15% display a green "Safe" badge
```

---

## Feature 6: Learning Materials, Past-Year Archive, RAG AI Study Tutor & AI/Manual Question Bank Exams

```gherkin
Feature: Learning Materials, Past-Year Archive, RAG AI Study Tutor & AI/Manual Question Bank Exams
  As a Student, Student Admin, Doctor, TA, or Admin
  I want a centralized academic library with past-year archives, RAG-grounded AI tutoring, and anti-cheat online exams
  So that students learn from verified course materials and instructors assess mastery efficiently

  Background:
    Given PostgreSQL 16 runs with the "pgvector" extension enabled for vector embeddings
    And Google Gemini API integration is configured for RAG tutoring and AI exam generation

  Scenario: Direct file upload with STUDENT_ADMIN instant publish vs. standard student moderation
    Given a "STUDENT_ADMIN", "DOCTOR", "TA", or "ADMIN" uploads lecture slides or a Past-Year Exam PDF (up to 20MB) via POST "/api/v1/materials/upload"
    When the file is saved to server storage
    Then its status is immediately set to "APPROVED" and published in the course library and Past-Year Archive
    And when a regular "STUDENT" uploads a summary, its status is set to "PENDING" until approved by a "DOCTOR", "TA", "STUDENT_ADMIN", or "ADMIN"

  Scenario: RAG AI Study Tutor answers grounded in uploaded course materials
    Given approved PDF/text materials for "CS204" have been chunked and indexed with embeddings
    When a "STUDENT" asks a conceptual question inside "/student/ai-hub" scoped to "CS204"
    Then the backend computes cosine similarity against "CS204" material chunks via "RagService"
    And injects the top matching lecture excerpts into the Gemini prompt
    And returns a grounded explanation citing the source material chunks

  Scenario: Doctor or TA generates an AI exam or builds a manual Question Bank exam
    Given an authenticated "DOCTOR" or "TA" on "/faculty/ai-studio"
    When they generate MCQ/True-False questions from course materials using AI or author custom questions manually
    And publish the exam with a time limit, start/end window, and question pool
    Then the exam becomes available to enrolled students in "/student/ai-hub"

  Scenario: Anti-cheat online exam submission and automated Gradebook recording
    Given an enrolled "STUDENT" starts a published exam in "/student/ai-hub"
    When the exam is active, the client monitors tab switches / focus loss and enforces the server-tracked countdown timer
    And when the student submits their answers (or the timer auto-submits) to POST "/api/v1/exams/{examId}/submit"
    Then the server validates the submission window, grades objective questions deterministically, and records anti-cheat telemetry flags
    And publishes the score directly to the instructor's Gradebook and the student's exam history
```

---

## Feature 7: Degree Audit (143h FCI Damanhour Bylaws), What-If GPA Simulator, Course Registration & AI Academic Advisor

```gherkin
Feature: Degree Audit (143h FCI Damanhour Bylaws), What-If GPA Simulator, Course Registration & AI Academic Advisor
  As an undergraduate Student at FCI Damanhour
  I want to track my 143 credit-hour graduation requirements, simulate GPA changes, register for courses, and identify prerequisite bottlenecks
  So that I graduate on time without violating university bylaws

  Background:
    Given the FCI Damanhour Credit-Hour Bylaws require 143 total credit hours across University, Faculty, Department (CS, IT, IS, AI, CYBER), and Elective categories
    And GPA-tiered credit load limits are enforced by "IbnAlHaythamBylawsValidator"

  Scenario: Viewing full 143-hour Degree Audit breakdown
    Given an authenticated "STUDENT" opens "/student/degree-audit"
    When the client fetches GET "/api/v1/academic/degree-audit/me"
    Then the dashboard displays completed hours, remaining hours out of 143, cumulative GPA, standing, and progress bars per bylaws category
    And lists passed, in-progress, and remaining mandatory/elective courses

  Scenario: What-If GPA Simulator projects target cumulative GPA
    Given a "STUDENT" on "/student/degree-audit" with 90 completed credit hours and a 3.10 CGPA
    When the student enters hypothetical letter grades (e.g., A, A-, B+) for current or planned courses in the What-If GPA Simulator
    Then the simulator calculates the projected semester GPA and new cumulative GPA instantaneously without mutating database records

  Scenario: Course Registration enforces prerequisites and GPA credit-hour caps
    Given an authenticated "STUDENT" on "/student/registration"
    When the student attempts to register for an advanced course without having passed its prerequisite
    Or attempts to exceed their GPA-permitted maximum credit hours for the semester
    Then "IbnAlHaythamBylawsValidator" blocks the registration with HTTP 400 Bad Request and specifies the exact missing prerequisite or credit cap
    And when all prerequisites and credit limits are satisfied, the enrollment is saved and linked to the student's timetable and course chat

  Scenario: AI Academic Advisor Bottleneck Graph identifies critical-path courses
    Given an authenticated "STUDENT" requests advising via GET "/api/v1/academic/advisor/bottlenecks"
    When the backend analyzes the directed prerequisite DAG against the student's transcript
    Then it identifies high-impact bottleneck courses that unlock the largest number of downstream courses
    And renders the prioritized recommendation plan with explanations
```

---

## Feature 8: Career Roadmaps, Announcements, AI Career Opportunities, Global Command Search, Notification Bell & Dean Executive Reports

```gherkin
Feature: Career Roadmaps, Announcements, AI Career Opportunities, Global Command Search, Notification Bell & Dean Executive Reports
  As any FCI Guide user or the Faculty Dean
  I want career guidance, official updates, instant global search, persistent notifications, and executive printable reports
  So that students stay career-ready and leadership has real-time institutional visibility

  Scenario: Exploring interactive Career Roadmaps by CS specialization
    Given an authenticated user opens Roadmaps ("/roadmaps", "/faculty/roadmaps", or "/student/roadmaps")
    When they select a specialization track (Backend, Frontend, AI/ML, Cybersecurity, Data Science, Mobile)
    Then the page displays structured milestones, recommended FCI courses, external resources, and skill progression steps

  Scenario: Publishing and filtering official Announcements
    Given an authenticated "ADMIN" or "DOCTOR" creates a targeted announcement (General, Academic, Exam, Urgent)
    When the announcement is submitted via POST "/api/v1/announcements"
    Then it is persisted in PostgreSQL, displayed in the unified Announcements feed, and dispatches persistent notifications to target users

  Scenario: AI-powered Career Opportunities ingestion (DEPI, ITI, NTI, MOE)
    Given an authenticated "ADMIN" pastes a raw training track announcement from DEPI, ITI, NTI, or MOE into "/opportunities"
    When they submit POST "/api/v1/opportunities/ingest"
    Then the backend calls Google Gemini to extract structured eligibility, curriculum summary, deadlines, and career impact
    And students can browse and filter the enriched opportunities in "/student/opportunities"

  Scenario: Global Command Search (Ctrl+K) across modules
    Given any authenticated user presses "Ctrl+K" (or "Cmd+K") anywhere in the web application
    When they type a query such as "Algorithms" or "Hall 2"
    Then the client queries GET "/api/v1/search?q=..."
    And displays instant categorized results (Courses, Materials, Announcements, Opportunities, Roadmaps, Campus Rooms) with keyboard navigation

  Scenario: Persistent Notification Bell Inbox with live SSE delivery
    Given an authenticated user is logged into any portal
    When a new announcement, exam publication, room relocation, or attendance alert occurs
    Then a persistent notification record is saved in PostgreSQL and pushed over SSE
    And the Notification Bell badge counter increments in real time
    And clicking the bell opens the inbox where users can mark individual or all notifications as read

  Scenario: Dean Executive Printable Reports
    Given an authenticated "ADMIN" (Dean) opens "/reports"
    When the page loads GET "/api/v1/admin/dashboard/stats" and executive report aggregates
    Then it renders institutional KPIs: total students/faculty by department, attendance & 25% denial rates, timetable room utilization, and library/exam metrics
    And clicking "Print / Export PDF" formats a clean, print-optimized executive report layout
```
