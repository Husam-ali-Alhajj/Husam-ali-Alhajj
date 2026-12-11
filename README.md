<h1 align="center">Husam Al Hajj</h1>

<p align="center"><b>Software Engineering Student · Backend &amp; Database Development</b></p>

<p align="center">Cyprus International University · Graduating January 2027 · Open to remote work and relocation</p>

<p align="center">
  <a href="https://linkedin.com/in/husam-alhajj-0b922038b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:Husam.alialhajj@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About me

- I work on backend APIs, databases and optimization algorithms.
- Software engineering trainee at Auraline Solution Ltd. (Aug–Sep 2026), working on a Flutter + Supabase app.
- Technical lead for the software side of a 6-person capstone team.
- Languages: English and Arabic.

## Tech stack

**Languages:**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white" alt="Dart">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++">

**Backend & Frameworks:**
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
<img src="https://img.shields.io/badge/JavaFX-007396?style=flat&logo=openjdk&logoColor=white" alt="JavaFX">
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter">
<img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React">

**Databases:**
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL">

**Tools:**
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="pytest">
<img src="https://img.shields.io/badge/Alembic-6BA81E?style=flat" alt="Alembic">
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black" alt="Render">
<img src="https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white" alt="Figma">

## Featured projects

### 🏭 U-Line Balancer
*Web app for industrial engineers that balances U-shaped assembly lines* · `Capstone ILE 401 · team of 6 · Oct–Dec 2026`

- **Line balancing** – assigns tasks to stations to use the fewest stations within the cycle time
- **Technical lead (software)** – split the work into 3 tracks (backend/GA, frontend, AI), wrote the project guide so each member could work independently, and handled all merges into `main`
- **Custom genetic algorithm** – written in Python for Type 1 balancing (up to 50 tasks); long runs are handled in the background (start, then poll for the result)
- **Backend** – FastAPI with PostgreSQL (Supabase), SQLAlchemy and Alembic migrations, plus user accounts with saved runs
- **Deployment** – deployed on Render with rate limiting

**Tech:**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black" alt="Render">

🔗 [View repository](https://github.com/Husam-ali-Alhajj/uline-balancer)

### 🎯 Lammatna
*Backend for an Arabic party trivia game played by teams on one shared screen* · `Team project · Jul–Oct 2026`

One person, the Control Manager, runs the whole game from a single device while teams compete in the same room. I led the backend: I planned the work in 9 sprints with task IDs and acceptance criteria, and wrote 44 of the 56 commits on `main`.

- **Game engine** – Classical and Ladder boards plus a Randomiser mode that draws questions one at a time; Normal, Feud (ranked answers, strikes and steals) and 4Pics (images revealed one by one) questions; speed and streak bonuses
- **59 REST endpoints** for matches, single-elimination championship brackets, a coin wallet with a ledger, and admin content management
- **Security-first design** – Argon2, rotating refresh tokens, role checks, rate limiting, and upload checks based on the actual file bytes
- **Question submissions** – part of the API: users can submit questions, and admins approve or reject them and can grant coins as a reward
- **Safe under concurrent requests** – row-level locks and single-transaction updates keep scores, coins and brackets consistent

**Tech:**
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white" alt="Prisma">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white" alt="Jest">
🔒 Private repository. The sections below explain how it works.

<details>
<summary><b>🏗️ Architecture</b></summary>

```mermaid
flowchart LR
  C["Client<br/>(React frontend, planned)"] -->|HTTPS + JSON| MW
  subgraph API["Express API · TypeScript"]
    MW["Middleware<br/>helmet · CORS · rate limit · auth checks"] --> RT["Routes<br/>59 endpoints"]
    RT --> SV["Services<br/>game rules · scoring · wallet · brackets"]
  end
  SV --> PR["Prisma ORM"] --> PB["PgBouncer<br/>transaction pooling"] --> DB[("PostgreSQL<br/>22 models")]
  SV -->|S3 API| R2[("Cloudflare R2<br/>images")]
```

**Layers.** Routes handle HTTP and input; services hold all game rules; Prisma talks to PostgreSQL. The app connects through PgBouncer, while migrations use a separate direct connection. Docker Compose runs Postgres and PgBouncer locally.

**How a move is processed**
1. The Control Manager picks a tile. The request passes the auth check and the match-owner check.
2. The service opens a transaction and locks the match row (`SELECT … FOR UPDATE`).
3. It reads the board state (one JSON field), applies the move, scores it and updates Feud/4Pics state if needed.
4. It saves and commits. If that was the last tile, the same transaction finishes the match, picks the winner and advances the championship bracket.

**Key decisions**

| Decision | Why |
|---|---|
| Whole board state in one JSON field per match | One design works for every game mode, with no table per mode |
| Row lock on every board change | Blocks double-submits and race conditions, and prepares for online play later |
| Feud/4Pics tiles set up only when picked | Keeps board creation fast |
| Match ownership through a single `creatorId` | Fits one-device play; replaced the player and team-member tables |
| Match end in one transaction | Winner, scores and bracket advance are saved together |

</details>

<details>
<summary><b>🔐 Security</b></summary>

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant D as Database
  U->>A: Sign up with phone number
  A->>D: Store verification code
  U->>A: Confirm code
  A->>D: Create account (password hashed with Argon2)
  U->>A: Log in
  A-->>U: Access token (15 min) + refresh cookie (7 days, httpOnly)
  U->>A: Refresh
  A->>D: Check token hash, revoke old token, save new one
  A-->>U: New access token + new refresh cookie
```

- **Authentication:** passwords hashed with Argon2. Access tokens last 15 minutes. Refresh tokens are stored only as SHA-256 hashes and replaced on every use, so an old token can't be reused.
- **Authorization:** middleware protects routes (`requireAuth`, `requireAdmin`, `requireMatchCreator`), and only the match creator can play a match's tiles. No API can make someone an admin; that's done only in the database. Routes that return questions are admin-only, so the full question library isn't exposed to players.
- **Abuse protection:** login and sign-up are rate-limited.
- **Uploads:** files are checked by their actual contents, not their name or declared type, and stored in Cloudflare R2 instead of on the API server.
- **Data integrity:** the coin balance check, balance update and ledger entry run in one transaction, so coins can't be double-spent. Admin actions are written to an audit log.
- **Basics:** helmet security headers, a CORS allow-list, httpOnly cookies, and secrets kept only in environment variables.

</details>

<details>
<summary><b>📌 Status</b></summary>

- **Done:** backend Sprints 0–8 (auth, content management, game modes, minigames, avatars, championships, coin wallet, audit log, security hardening). Tested with live API checks and Jest tests for scoring, minigame logic and API routes.
- **Added after Sprint 8:** question submissions with admin review, timer settings, and a reworked Randomiser mode that draws questions one at a time.
- **Paused.** Next steps would be: frontend (React, Vite, Tailwind, Zustand), a real SMS provider, a production Docker image and deployment.
- The real-time Hive mode in the same repository was built by a teammate and isn't covered here.

</details>

### ☕ Rosewater Café
*28-screen membership app for a café* · `Internship · Auraline Solution Ltd. · Aug–Sep 2026`

- **Member features** – plans, QR door entry, monthly allowance tracking and private event booking
- **Database** – helped design the PostgreSQL database and its Row Level Security policies
- **Languages and process** – contributed English and Arabic support, and worked in 10 short sprints

**Tech:**
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter">
<img src="https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white" alt="Dart">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">

🔗 [View repository](https://github.com/Husam-ali-Alhajj/rosewater-cafe)

### 🎓 Student Information System
*System for managing students, courses and grades* · `Course project`

- **3 roles** – admin, teacher and student, each limited to its own actions
- **Academic records** – courses, enrollments, grades, attendance, GPA and academic standing
- **Security and structure** – bcrypt password hashing, with business logic kept separate from database access

**Tech:**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL">

🔗 [View repository](https://github.com/Husam-ali-Alhajj/Student-Grades-Management-System)

### 🚗 Car Rental Management System
*Rental system for customers, staff and managers* · `Software Engineering course project`

- **Interface** – Console application
- **Role-based screens** – customers rent and return cars, checkers inspect returned cars, managers manage staff and the fleet
- **Design** – vehicle types modelled with inheritance, MySQL through JDBC, designed with UML and run with Scrum

**Tech:**
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL">

🔗 [View repository](https://github.com/Husam-ali-Alhajj/CARRENTAL)

### 📊 Sales Management System
*Desktop app for managing a company's sales data* · `Database course project`

- **Data management** – JavaFX app on a Supabase database for products, suppliers, customers, orders and payments
- **Database design** – designed from an ERD, with full CRUD and optimized queries

**Tech:**
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/JavaFX-007396?style=flat&logo=openjdk&logoColor=white" alt="JavaFX">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">

<!-- more projects -->

---

<p align="center">Open to junior / graduate software engineering roles. Feel free to reach out.</p>
