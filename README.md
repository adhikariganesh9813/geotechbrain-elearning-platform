# GeoTechBrain — PE Geotechnical Exam Prep Platform

**Live:** [www.geotechbrain.com](https://www.geotechbrain.com) · **Role:** Sole developer (design, backend, database, frontend, payments, deployment)

> GeoTechBrain is a commercial product, so its source code is private. This repository documents **how the system is designed and built**: architecture, data model, and key engineering decisions. Code walkthroughs are available on request.

---

## Screenshots

<p align="center">
  <img src="https://www.geotechbrain.com/images/optimized/platform-hero-preview.jpg?v=20260822-image-optimization" alt="GeoTechBrain dashboard and study workspace" width="100%"/>
</p>

| Full-length timed CBT test | Practice by topic |
|---|---|
| <img src="https://www.geotechbrain.com/images/optimized/platform-full-length-cbt-test.jpg?v=20260822-image-optimization" alt="Timed CBT test workspace with question navigation and reference panel"/> | <img src="https://www.geotechbrain.com/images/optimized/platform-practice-by-topic.jpg?v=20260822-image-optimization" alt="Practice mode with topic progress cards"/> |

## What it does

An e-learning platform for engineers preparing for the **PE Civil – Geotechnical** licensing exam.

| For students | For admins |
|---|---|
| Two full-length timed practice exams (auto-save, pause/resume, review) | Database-driven role-based access |
| Topic-based practice with instant answer checking | Question-bank export to PDF/HTML (LaTeX math rendered) |
| Custom quiz simulator (pick topics, question count, order) | Full platform access without billing |
| Lecture videos that resume where you left off | |
| Email OTP sign-up and password reset · free demo + paid full access (Stripe) | |

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express 5 (layered MVC: routes → controllers → services → models) |
| Database | MySQL (mysql2 connection pool), MySQL-backed sessions |
| Frontend | HTML, CSS, vanilla JavaScript (responsive, mobile/tablet support) |
| Payments | Stripe Checkout + signed webhooks |
| Email | Brevo transactional email (OTP verification, password reset) |
| Security | bcrypt, Helmet, CORS allowlist, tiered rate limiting, HTTPS + canonical host redirect |
| Exports | Playwright (headless Chromium) with PDFKit fallback, KaTeX for math |

## System architecture

```mermaid
flowchart TB
    U["Student / Admin (browser)"] -->|HTTPS| MW

    subgraph APP["Express 5 server · Node.js"]
        MW["Middleware: Helmet · CORS · rate limits · sessions · auth + plan gate"]
        FE["Static frontend: HTML / CSS / JS"]
        R["Routes: auth · quiz · practice · attempts · content · billing · account · admin"]
        C["Controllers"]
        S["Services: plans · sessions · schema · export · email · Stripe"]
        M["Models: questions · quizzes · practice · plans"]
        MW --> FE
        MW --> R --> C --> S --> M
    end

    M --> DB[("MySQL: app data + sessions")]
    S --> STRIPE["Stripe Checkout + webhooks"]
    S --> MAIL["Brevo email OTP"]
    S --> PDF["Playwright / PDFKit + KaTeX exports"]
    STRIPE -. "payment webhook" .-> MW
```

**Request pipeline:** HTTPS/canonical redirect → security headers & CORS → Stripe webhook (raw body, before JSON parsing, for signature verification) → body parsing → MySQL-backed session → tiered rate limits (API / auth / OTP) → static-file protection → public pages, or auth + plan check for protected pages → API routes → JSON 404 guard.

## Data model (core tables)

```mermaid
erDiagram
    USERS ||--o{ ATTEMPTS : takes
    USERS ||--o{ USER_VIDEO_PROGRESS : watches
    USERS ||--o{ PASSWORD_RESETS : requests
    SUBSCRIPTION_PLANS ||--o{ USERS : "grants access"
    MOCK_TESTS ||--o{ ATTEMPTS : "is taken as"
    TOPICS ||--o{ SUBTOPICS : contains
    TOPICS ||--o{ QUESTIONS : groups
    SUBTOPICS ||--o{ QUESTIONS : groups
    ATTEMPTS ||--o{ ATTEMPT_QUESTIONS : includes
    QUESTIONS ||--o{ ATTEMPT_QUESTIONS : "appears in"
    ATTEMPTS ||--o{ ATTEMPT_QUESTION_SNAPSHOTS : freezes
    ATTEMPTS ||--o{ ATTEMPT_RESPONSES : records
    ATTEMPTS ||--|| ATTEMPT_STATS : summarizes
    VIDEOS ||--o{ USER_VIDEO_PROGRESS : tracks

    USERS {
        int id PK
        string email UK
        string password_hash
        string role
        int plan_id FK
        datetime plan_expires_at
    }
    ATTEMPTS {
        int id PK
        int user_id FK
        string source_type
        string status
        int time_remaining_s
        int current_index
        datetime last_heartbeat_at
    }
    QUESTIONS {
        int id PK
        int topic_id FK
        int subtopic_id FK
        string question_type
        json options_json
        json correct_options_json
    }
    ATTEMPT_QUESTION_SNAPSHOTS {
        int attempt_id FK
        int question_id
        text stem
        json options_json
        text solution_steps
    }
    ATTEMPT_RESPONSES {
        int attempt_id FK
        int question_id FK
        json chosen_options_json
        bool is_correct
        bool flagged
        int time_spent_seconds
    }
```

Also in the schema: `pending_signups` (OTP-verified registration), `sessions` (server-side session store), and lookup tables for plans and content.

## Key engineering decisions

- **Immutable question snapshots.** When a test starts, each question is copied into a per-attempt snapshot. Editing or deleting a question later never changes a student's past results or review.
- **Resilient timed exams.** Attempts track remaining time, current position and a heartbeat, with auto-save, so students can pause, refresh or lose connection without losing progress.
- **Server-side sessions in MySQL** instead of JWTs, so sessions can be revoked and survive server restarts.
- **Payments done safely.** The Stripe webhook is mounted before JSON parsing so its signature can be verified on the raw body; access is granted only from verified webhook events.
- **Tiered rate limiting** with separate limits for general API, login and OTP endpoints to block brute-force and OTP abuse.
- **Startup schema auto-migration** that adds missing columns and tables, so deployments don't break on an older database.
- **Refactor without regressions.** The backend began as a single ~6,000-line `app.js`. I reorganized it into a layered config / utils / middleware / models / services / controllers / routes structure with **no behavior change**: same routes, SQL, responses and auth flows.
- **AI performance summaries (prototype).** I built an LLM feature (DeepSeek API) that writes personalized performance summaries from quiz results. It is disabled for the v1 launch while the core product is validated.

## Contact

Ganesh Adhikari · [LinkedIn](https://www.linkedin.com/in/adganesh) · [Portfolio](https://adhikariganesh9813.github.io) · adhikariganesh9813@gmail.com
