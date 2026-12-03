<div align="center">

<img src="frontend/src/assets/logo.jpg" alt="JeevantaX Logo" width="120" />

# JeevantaX

**An integrated digital health, appointment scheduling, wellness resource, and AI-assisted care platform, unifying web workflows and Telegram bot access.**

![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java%2021-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google&logoColor=white)
![Telegram](https://img.shields.io/badge/Bot-Telegram-26A5E4?logo=telegram&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)
![ESLint](https://img.shields.io/badge/Lint-ESLint-4B32C3?logo=eslint&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

[Live Demo](#) · [Report Bug](https://github.com/GANESH-0-0-7/JeevantaX_0.1/issues) · [Request Feature](https://github.com/GANESH-0-0-7/JeevantaX_0.1/issues)

</div>

---

## 📑 Table of Contents

1. [Introduction](#-introduction)
2. [Key Features](#-key-features)
3. [Problem Statement](#-problem-statement)
4. [Tech Stack](#-tech-stack)
5. [System Architecture](#-system-architecture)
6. [Project Structure](#-project-structure)
7. [Frontend Architecture](#-frontend-architecture)
8. [Backend Architecture](#-backend-architecture)
9. [Database Design](#-database-design)
10. [API Overview](#-api-overview)
11. [Authentication & Authorization](#-authentication--authorization)
12. [Application Workflow](#-application-workflow)
13. [Getting Started](#-getting-started)
14. [Environment Variables](#-environment-variables)
15. [Screenshots](#-screenshots)
16. [Roadmap](#-roadmap)
17. [Technical Challenges & Solutions](#-technical-challenges--solutions)
18. [Contributing](#-contributing)
19. [Author](#-author)

---

## 🌿 Introduction

**JeevantaX** is a full-stack healthcare and wellness platform built as a **monorepo**:

| Workspace | Description |
|-----------|-------------|
| `frontend/` | React + Vite single-page application |
| `backend_spring/` | Java 21 + Spring Boot API server and Telegram bot |
| `output/` | Project screenshots used in this README |

The platform offers role-aware experiences for **patients**, **doctors/therapists**, and **public visitors**. It combines:

- 📅 Appointment booking
- 🩺 Symptom exploration
- 🔐 A personal health vault
- 🤖 AI assistance powered by Google Gemini
- 💬 Conversational access through a Telegram bot

> **Scope note:** This document is derived from the repository structure and module inventory. Exact HTTP routes, schema fields, dependency versions, and configuration property names live in the source files. Cross-check them during local setup. Spring Boot class names listed here mirror the original module inventory and should be verified against the source.

---

## ✨ Key Features

| Feature | Description | Key Files |
|---------|-------------|-----------|
| 👥 **Role-based access** | Separate onboarding and dashboards for patients and doctors, enforced on client and server | `SelectRole.jsx`, `PatientDashboard.jsx`, `DoctorDashboard.jsx`, `JwtAuthenticationFilter.java`, `SecurityConfig.java` |
| 📅 **Appointment scheduling** | Find a therapist, enter booking details, pick a slot, confirm | `TherapistFinder.jsx`, `BookAppointment.jsx`, `TimeSlot.jsx`, `ConfirmPage.jsx` |
| 🩺 **Symptom checker & AI** | Interactive symptom exploration backed by Gemini | `SymptomChecker.jsx`, `ai.store.js`, `GeminiClient.java`, `SymptomUtils.java` |
| 🗄️ **Personal health vault** | Store and manage personal health records | `VaultPage.jsx`, `VaultController.java`, `Vault.java` |
| 💬 **Telegram bot** | Conversational access outside the web app | `TelegramBot.java` |
| ⏳ **Cold-start UX** | Loaders that give feedback while a sleeping cloud backend wakes up | `BackendConnectionLoader.jsx`, `BackendWakeupLoader.jsx`, `Spinner.jsx` |

---

## 🎯 Problem Statement

Patients and care seekers often juggle fragmented tools for:

- initial symptom guidance,
- finding specialists or therapists,
- scheduling and confirming appointments,
- keeping personal records accessible.

Web portals alone can also feel distant when users want a quick conversational touchpoint, or clear feedback while a cloud backend wakes from idle.

**JeevantaX** brings these needs into one monorepo: a role-aware React client with connection/wake-up loaders and route guards, a Java Spring Boot backend, Gemini-backed AI helpers, vault and appointment modules, and a Telegram bot.

---

## 🧰 Tech Stack

| Layer | Technology | Evidence in Repo |
|-------|-----------|------------------|
| **Frontend** | React (JSX) | `frontend/src/App.jsx`, `main.jsx`, `pages/*.jsx` |
| **Build tool (frontend)** | Vite | `vite.config.js`, `index.html` |
| **Linting** | ESLint | `eslint.config.js` |
| **Styling** | CSS + image assets | `index.css`, `assets/*.jpg` |
| **State** | Client-side stores | `auth.store.js`, `appointment.store.js`, `ai.store.js` |
| **Frontend hosting** | Vercel | `frontend/vercel.json` |
| **Backend** | Java 21, Spring Boot 3.x (Spring Web, REST controllers) | `backend_spring/pom.xml`, `JeevantaXApplication.java` |
| **Build tool (backend)** | Maven | `backend_spring/pom.xml` |
| **Security** | Spring Security + JWT (token delivered via cookie), `BCryptPasswordEncoder` for passwords (`TODO: confirm in source`) | `security/`, `config/SecurityConfig.java` |
| **Database** | Configured in `application.properties` (`TODO: specify, e.g. MongoDB`), accessed through Spring Data MongoDB / JPA | `backend_spring/src/main/resources/application.properties`, `config/DatabaseConfig.java`, `entity/*.java` |
| **AI** | Google Gemini | `integration/gemini/GeminiClient.java` |
| **Messaging** | Telegram Bot API | `integration/telegram/TelegramBot.java` |

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients & Channels"]
        WebClient["🌐 Web Users<br/>(Patients / Doctors / Visitors)"]
        TgClient["📱 Telegram Users"]
    end

    subgraph Frontend["Frontend (frontend/)"]
        UI["React Pages & Components<br/>(Navbar, Guards, Loaders)"]
        Store["State Stores<br/>(auth, appointment, ai)"]
    end

    subgraph Backend["Backend (backend_spring/), Spring Boot"]
        Entry["Application Entry (JeevantaXApplication)<br/>+ Spring Security Filter Chain<br/>(JwtAuthenticationFilter)"]
        Routes["REST Controllers & Services<br/>(auth, appointment, vault,<br/>ai, therapist, list)"]
        Utils["Utilities & Integrations<br/>(GeminiClient, SymptomUtils,<br/>JwtService / CookieService)"]
        Bot["Telegram Bot<br/>(TelegramBot)"]
    end

    subgraph Persistence["Database Layer"]
        DB[("Database via Spring Data<br/>(User, Appointment, Vault)")]
    end

    subgraph External["External Services"]
        GeminiAPI["Google Gemini API"]
        TelegramAPI["Telegram Bot API"]
    end

    WebClient -->|HTTPS| UI
    UI <--> Store
    Store -->|HTTP / API| Entry
    Entry --> Routes
    Routes --> Utils
    Routes --> DB
    Utils -->|Prompts| GeminiAPI
    TgClient <--> TelegramAPI
    Bot <--> TelegramAPI
    Bot -.->|Shared logic / data| DB
```

---

## 📁 Project Structure

<details>
<summary><b>Click to expand the full tree</b></summary>

```text
JeevantaX_0.1/
├── .gitignore
├── README.md
├── backend_spring/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/jeevantax/            # base package: TODO confirm
│       │   │   ├── JeevantaXApplication.java  # Application entry point
│       │   │   ├── config/
│       │   │   │   ├── SecurityConfig.java    # Security filter chain, CORS, role rules
│       │   │   │   └── DatabaseConfig.java    # Database configuration
│       │   │   ├── controller/
│       │   │   │   ├── AiController.java
│       │   │   │   ├── AppointmentController.java
│       │   │   │   ├── AuthController.java
│       │   │   │   ├── ListController.java
│       │   │   │   ├── TherapistController.java
│       │   │   │   ├── TelegramController.java   # placeholder (webhook not wired)
│       │   │   │   └── VaultController.java
│       │   │   ├── service/                   # business logic for each controller
│       │   │   │   └── impl/
│       │   │   ├── repository/
│       │   │   │   ├── AppointmentRepository.java
│       │   │   │   ├── UserRepository.java
│       │   │   │   └── VaultRepository.java
│       │   │   ├── entity/
│       │   │   │   ├── Appointment.java
│       │   │   │   ├── User.java
│       │   │   │   └── Vault.java
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   └── response/
│       │   │   ├── security/
│       │   │   │   ├── JwtAuthenticationFilter.java  # validates JWT on each request
│       │   │   │   ├── JwtService.java               # token generation / validation
│       │   │   │   └── CookieService.java            # sets auth token as cookie
│       │   │   ├── integration/
│       │   │   │   ├── gemini/
│       │   │   │   │   └── GeminiClient.java
│       │   │   │   └── telegram/
│       │   │   │       └── TelegramBot.java
│       │   │   ├── exception/                 # global exception handling
│       │   │   └── util/
│       │   │       └── SymptomUtils.java
│       │   └── resources/
│       │       └── application.properties
│       └── test/
│           └── java/com/jeevantax/            # Gemini connectivity check: TODO
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── vercel.json
│   ├── eslint.config.js
│   ├── package.json
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── index.css
│       ├── assets/               # 20 visual assets
│       ├── components/
│       │   ├── BackendConnectionLoader.jsx
│       │   ├── BackendWakeupLoader.jsx
│       │   ├── DoctorOnly.jsx
│       │   ├── HospitalMap.jsx       # placeholder (0 bytes)
│       │   ├── Navbar.jsx
│       │   ├── PatientOnly.jsx
│       │   ├── ProtectedRoute.jsx
│       │   ├── RestrictedRoute.jsx
│       │   └── Spinner.jsx
│       ├── pages/
│       │   ├── PublicHome.jsx · Home.jsx · JeevantaX.jsx
│       │   ├── Login.jsx · Signup.jsx · SelectRole.jsx
│       │   ├── PatientDashboard.jsx · DoctorDashboard.jsx
│       │   ├── TherapistFinder.jsx · BookAppointment.jsx
│       │   ├── TimeSlot.jsx · ConfirmPage.jsx
│       │   └── SymptomChecker.jsx · VaultPage.jsx
│       └── store/
│           ├── auth.store.js
│           ├── appointment.store.js
│           └── ai.store.js
└── output/                       # Screenshots used in this README
    ├── JeevantaBot.png
    ├── WhatsApp Image 2026-12-03 at 6.43.06 PM.jpeg
    ├── WhatsApp Image 2026-12-03 at 6.43.06 PM (5).jpeg
    ├── booking.png
    ├── careMate.png
    ├── choose_role.png
    ├── doctaor_dahbord.png
    ├── doctor_login.png
    ├── filling_appomirnt.png
    ├── findMe.png
    ├── loginofpateint.png
    ├── paintent_dashboard.png
    ├── paitent_dshaboard.png
    ├── selct_slot.png
    ├── tel_bot2.jpeg
    ├── tel_bot4.jpeg
    ├── telgeom_part1.jpeg
    ├── telgram_bot5.jpeg
    └── valt.png
```

</details>

---

## 🎨 Frontend Architecture

| Layer | Contents |
|-------|----------|
| **Entry & shell** | `main.jsx` mounts React into `index.html`. `App.jsx` configures routes and layout. `index.css` holds global styles. |
| **Landing pages** | `PublicHome.jsx`, `Home.jsx`, `JeevantaX.jsx` |
| **Auth & roles** | `Login.jsx`, `Signup.jsx`, `SelectRole.jsx` |
| **Dashboards** | `PatientDashboard.jsx`, `DoctorDashboard.jsx` |
| **Booking flow** | `TherapistFinder.jsx` → `BookAppointment.jsx` → `TimeSlot.jsx` → `ConfirmPage.jsx` |
| **Health tools** | `SymptomChecker.jsx`, `VaultPage.jsx` |
| **Route guards** | `ProtectedRoute.jsx`, `PatientOnly.jsx`, `DoctorOnly.jsx`, `RestrictedRoute.jsx` |
| **Feedback UI** | `Navbar.jsx`, `BackendConnectionLoader.jsx`, `BackendWakeupLoader.jsx`, `Spinner.jsx` |
| **State stores** | `auth.store.js` (session), `appointment.store.js` (booking state), `ai.store.js` (AI/symptom interaction) |

> ⚠️ `HospitalMap.jsx` is currently an empty placeholder.

---

## ⚙️ Backend Architecture

The backend lives in `backend_spring/`. It is a **Spring Boot** application following a layered **controller → service → repository → entity** layout, with security, integration, and utility components alongside.

| Module | Responsibility |
|--------|----------------|
| `JeevantaXApplication.java` | Spring Boot entry point; bootstraps the application context, database connection, security, and controllers |
| `config/DatabaseConfig.java` | Establishes and configures the database connection (together with `application.properties`) |
| `config/SecurityConfig.java` | Spring Security filter chain, CORS, and role-based authorization rules |
| `controller/` | REST controllers: `Auth`, `Appointment`, `Vault`, `Ai`, `Therapist`, `List`, `Telegram` (placeholder) |
| `service/` & `service/impl/` | Business logic for each controller module |
| `repository/` | Spring Data repositories for `User`, `Appointment`, and `Vault` |
| `entity/` | Persistence classes for `User`, `Appointment`, and `Vault` |
| `dto/` | Request and response objects exchanged with the React client |
| `security/JwtAuthenticationFilter.java` | Verifies credentials/tokens before requests reach protected controllers |
| `security/JwtService.java`, `security/CookieService.java` | Generate auth tokens and set them as cookies |
| `integration/gemini/GeminiClient.java` | Google Gemini integration |
| `util/SymptomUtils.java` | Symptom-related helper logic |
| `integration/telegram/TelegramBot.java` | Telegram bot command/message handling |
| `exception/` | Global exception handling for API errors |

---

## 🗃 Database Design

| Model | Entity | Responsibility |
|-------|--------|----------------|
| `User.java` | **User** | Account records, credentials, role metadata (patient/doctor) |
| `Appointment.java` | **Appointment** | Consultations, time slots, booking status; links patients and doctors |
| `Vault.java` | **Vault** | Personal health record entries owned by users |

```mermaid
erDiagram
    USER ||--o{ APPOINTMENT : "books or conducts"
    USER ||--o{ VAULT : "owns records"
```

> 📝 Exact field names, types, indexes, and references are defined in the entity classes. The database engine is configured in `application.properties` (`TODO: specify, e.g. MongoDB`) and accessed through Spring Data MongoDB / JPA accordingly. `TODO:` add a field-level ER diagram once finalized.

---

## 🔌 API Overview

| Controller | Service | Domain | Notes |
|------------|---------|--------|-------|
| `AuthController` | `AuthService` | Authentication & session | Uses `JwtService`, `CookieService`, and `JwtAuthenticationFilter` |
| `AppointmentController` | `AppointmentService` | Appointments | Booking, slot selection, dashboard views |
| `VaultController` | `VaultService` | Health vault | Manage user vault entries |
| `AiController` | `AiService` | AI & symptoms | Uses `GeminiClient` and `SymptomUtils` |
| `TherapistController` | `TherapistService` | Therapists / specialists | Powers `TherapistFinder.jsx` |
| `ListController` | `ListService` | Catalog / list data | Supplies list data to client views |
| `TelegramController` | n/a | Telegram webhook | Placeholder, bot logic is in `TelegramBot` |

<details>
<summary><b>Endpoint reference template (fill in from source)</b></summary>

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `TODO` | `TODO` | `TODO` | `TODO` |

</details>

> Exact methods, paths, payloads, and responses are defined in the `@RestController` classes under `backend_spring/src/main/java/.../controller/` and their DTOs. Consider adding OpenAPI/Swagger docs (see [Roadmap](#-roadmap)).

---

## 🔐 Authentication & Authorization

```mermaid
sequenceDiagram
    participant U as User
    participant FE as React Client
    participant API as Spring Boot API
    participant MW as JwtAuthenticationFilter
    participant DB as Database

    U->>FE: Submit login / signup
    FE->>API: Auth request
    API->>DB: Verify / create user
    API-->>FE: Token set via cookie (JwtService / CookieService)
    FE->>FE: Update auth.store.js
    U->>FE: Open protected page
    FE->>API: Request with cookie
    API->>MW: Validate token
    MW-->>API: Attach user context (Spring Security context)
    API-->>FE: Protected data
```

**Backend**

- `JwtService` and `CookieService` issue JWT tokens via cookies after sign-up or login.
- `JwtAuthenticationFilter` is registered in the **Spring Security** filter chain. It validates the token and attaches the authenticated user to the security context before controllers run.
- Passwords are encoded with `BCryptPasswordEncoder` (`TODO: confirm in source`).
- Role-based rules (patient / doctor) are configured in `SecurityConfig.java`.

**Frontend**

- `auth.store.js` tracks session state.
- `ProtectedRoute.jsx` restricts pages to signed-in users.
- `PatientOnly.jsx` and `DoctorOnly.jsx` gate role-specific dashboards.
- `RestrictedRoute.jsx` applies additional restrictions configured in `App.jsx`.

---

## 🔄 Application Workflow

```mermaid
flowchart LR
    A[Landing<br/>PublicHome / Home] --> B[Signup / Login]
    B --> C[SelectRole]
    C -->|Patient| D[PatientDashboard]
    C -->|Doctor| E[DoctorDashboard]
    D --> F[TherapistFinder]
    F --> G[BookAppointment]
    G --> H[TimeSlot]
    H --> I[ConfirmPage]
    D --> J[SymptomChecker]
    D --> K[VaultPage]
```

1. **Onboarding:** users arrive via `PublicHome.jsx` or `Home.jsx`, sign up or log in, and choose a role.
2. **Dashboard routing:** role guards send users to the patient or doctor dashboard.
3. **Booking:** find a specialist, enter details, pick a slot, confirm (via `appointment.store.js` and the appointments API).
4. **AI assistance:** `SymptomChecker.jsx` → `ai.store.js` → `AiController` → `AiService` → `GeminiClient` / `SymptomUtils`.
5. **Vault:** authenticated users manage records through `VaultPage.jsx` and the vault API.
6. **Telegram:** users interact with the bot implemented in `TelegramBot.java`.

---

## 🚀 Getting Started

### Prerequisites

- [Java Development Kit (JDK) 21](https://adoptium.net/)
- [Apache Maven](https://maven.apache.org/) 3.9+ (`TODO: or use a Maven wrapper if included`)
- [Node.js](https://nodejs.org/) (LTS recommended) and npm (for the React frontend)
- A database instance compatible with the configuration in `application.properties`
- A Google Gemini API key
- A Telegram Bot token (only for the Telegram bot, from [@BotFather](https://t.me/BotFather))

### 1. Clone the repository

```bash
git clone https://github.com/GANESH-0-0-7/JeevantaX_0.1.git
cd JeevantaX_0.1
```

### 2. Install dependencies

```bash
# Backend (downloads Maven dependencies and builds the project)
cd backend_spring
mvn clean install

# Frontend
cd ../frontend
npm install
```

### 3. Configure environment variables

See [Environment Variables](#-environment-variables).

### 4. Run the app

```bash
# Terminal 1: backend
cd backend_spring
mvn spring-boot:run

# Terminal 2: frontend
cd frontend
npm run dev
```

### Optional scripts

```bash
cd backend_spring

# Run the Telegram bot
# TODO: specify how the bot is started (e.g. enabled via a property / Spring profile)
mvn spring-boot:run

# Verify your Gemini setup
# TODO: specify the Gemini connectivity check (e.g. a test class under src/test)
mvn test
```

### Production build

```bash
# Backend: executable JAR
cd backend_spring
mvn clean package
java -jar target/<artifact-name>.jar     # TODO: confirm artifact name in pom.xml

# Frontend
cd frontend
npm run build
```

---

## 🔑 Environment Variables

The backend reads its configuration from `backend_spring/src/main/resources/application.properties`, which references environment variables through `${...}` placeholders, so no secrets are committed. `.env` files remain git-ignored for `frontend/`. The variable and property **names below are placeholders**. Confirm the real names in the source files listed.

**`backend_spring/src/main/resources/application.properties`**

```properties
# Server (see JeevantaXApplication.java)
server.port=${PORT:5000}

# Database (see config/DatabaseConfig.java)
# TODO: specify the database; e.g. for MongoDB:
spring.data.mongodb.uri=${DATABASE_URI}
# For a relational database, use spring.datasource.* and spring.jpa.* instead.

# Auth (see security/JwtService.java, security/JwtAuthenticationFilter.java)
jwt.secret=${JWT_SECRET}

# AI (see integration/gemini/GeminiClient.java)
gemini.api-key=${GEMINI_API_KEY}

# Telegram (see integration/telegram/TelegramBot.java)
telegram.bot.token=${TELEGRAM_BOT_TOKEN}
```

**Backend environment variables (set in your OS or IDE run configuration)**

```env
PORT=5000
DATABASE_URI=your_database_connection_string
JWT_SECRET=your_long_random_secret
GEMINI_API_KEY=your_gemini_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
```

<details>
<summary><b>Setting environment variables on Windows (PowerShell) and macOS/Linux</b></summary>

```powershell
# Windows PowerShell (current session)
$env:DATABASE_URI="your_database_connection_string"
$env:JWT_SECRET="your_long_random_secret"
$env:GEMINI_API_KEY="your_gemini_api_key"
$env:TELEGRAM_BOT_TOKEN="your_telegram_bot_token"
```

```bash
# macOS / Linux
export DATABASE_URI="your_database_connection_string"
export JWT_SECRET="your_long_random_secret"
export GEMINI_API_KEY="your_gemini_api_key"
export TELEGRAM_BOT_TOKEN="your_telegram_bot_token"
```

</details>

**`frontend/.env`**

```env
# Backend API base URL (see frontend/src/store/*.js)
VITE_API_URL=http://localhost:5000
```

> 🔒 Never commit real secrets. Rotate any key that was ever pushed to Git.

---

## 📸 Screenshots

All screenshots are stored in the [`output/`](output/) folder of this repository.

### 🏠 Branding & Landing

| CareMate | FindMe | JeevantaX Bot |
|:---:|:---:|:---:|
| ![CareMate](output/careMate.png) | ![FindMe](output/findMe.png) | ![JeevantaX Bot](output/JeevantaBot.png) |

### 🔐 Authentication & Role Selection

| Patient Login | Doctor Login | Choose Role |
|:---:|:---:|:---:|
| ![Patient Login](output/loginofpateint.png) | ![Doctor Login](output/doctor_login.png) | ![Choose Role](output/choose_role.png) |

### 📊 Dashboards

| Patient Dashboard | Patient Dashboard (Alt View) | Doctor Dashboard |
|:---:|:---:|:---:|
| ![Patient Dashboard](output/paintent_dashboard.png) | ![Patient Dashboard Alt](output/paitent_dshaboard.png) | ![Doctor Dashboard](output/doctaor_dahbord.png) |

### 📅 Appointment Booking Flow

| 1. Booking | 2. Fill Appointment Details | 3. Select Time Slot |
|:---:|:---:|:---:|
| ![Booking](output/booking.png) | ![Filling Appointment](output/filling_appomirnt.png) | ![Select Slot](output/selct_slot.png) |

### 🗄️ Health Vault

| Vault |
|:---:|
| ![Vault](output/valt.png) |

### 💬 Telegram Bot

| Bot Intro | Chat 1 | Chat 2 | Chat 3 |
|:---:|:---:|:---:|:---:|
| ![Telegram Part 1](output/telgeom_part1.jpeg) | ![Telegram Bot 2](output/tel_bot2.jpeg) | ![Telegram Bot 4](output/tel_bot4.jpeg) | ![Telegram Bot 5](output/telgram_bot5.jpeg) |

### 📱 Additional Screenshots

| Screenshot 1 | Screenshot 2 |
|:---:|:---:|
| ![Additional 1](output/WhatsApp%20Image%202026-12-03%20at%206.43.06%20PM.jpeg) | ![Additional 2](output/WhatsApp%20Image%202026-12-03%20at%206.43.06%20PM%20%285%29.jpeg) |

Bundled UI assets used by the frontend live in `frontend/src/assets/` (e.g. `bot1.jpg`, `bot2.jpg`, `symptom.jpg`, `therapist.jpg`).

---

## 🗺 Roadmap

- [x] Role-based dashboards for patients and doctors
- [x] Multi-step appointment booking flow
- [x] Gemini-powered AI and symptom checker
- [x] Personal health vault
- [x] Backend cold-start loaders
- [x] Telegram bot (core logic in `TelegramBot.java`)
- [ ] Implement `HospitalMap.jsx` (nearby hospital map)
- [ ] Wire up `TelegramController` (webhook support)
- [ ] Automated tests (unit and integration for auth, appointments, vault, guards)
- [ ] OpenAPI/Swagger docs and schema/migration notes
- [ ] Structured logging, error monitoring, and a health-check endpoint
- [ ] CI pipeline (lint + test on pull requests)

---

## 🧩 Technical Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| **Multi-role, multi-step flows** across unauthenticated entry, role selection, dashboards, and a 4-step booking process | Separate client state stores (`auth`, `appointment`, `ai`) from route guards (`ProtectedRoute`, `PatientOnly`, `DoctorOnly`, `RestrictedRoute`) to keep navigation and state boundaries clear |
| **Backend cold starts** on cloud hosting | Dedicated `BackendConnectionLoader`, `BackendWakeupLoader`, and `Spinner` components give explicit feedback while requests resolve |
| **Bridging web and chat channels** | Telegram bot logic is isolated in `TelegramBot.java`, separate from the REST controllers, while AI components (`GeminiClient`, `SymptomUtils`) remain reusable |

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Please run `npm run lint` in `frontend/` and `mvn clean verify` in `backend_spring/` before submitting.

---

## ⚠️ Disclaimer

JeevantaX provides informational and organizational tools only. AI-generated and symptom-checker output is **not a medical diagnosis** and is no substitute for professional medical advice. In an emergency, contact your local emergency services.

---

## 👤 Author

**JeevantaX** is a full-stack web and bot monorepo (React/Vite client + Java Spring Boot API and Telegram bot).

- **Name:** `TODO`
- **GitHub:** [@GANESH-0-0-7](https://github.com/GANESH-0-0-7)
- **LinkedIn:** `TODO`
- **Email:** `TODO`

## 📄 License

`TODO:` add a LICENSE file (e.g. MIT) and reference it here.

---

<div align="center">

⭐ If you find this project useful, please consider giving it a star! ⭐

</div>
