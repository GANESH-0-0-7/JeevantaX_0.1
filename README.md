<div align="center">

<img src="frontend/src/assets/logo.jpg" alt="JeevantaX Logo" width="120" />

# JeevantaX

**An integrated digital health, appointment scheduling, wellness resource, and AI-assisted care platform, unifying web workflows and Telegram bot access.**

![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google&logoColor=white)
![Telegram](https://img.shields.io/badge/Bot-Telegram-26A5E4?logo=telegram&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)
![ESLint](https://img.shields.io/badge/Lint-ESLint-4B32C3?logo=eslint&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

[Live Demo](#) · [Report Bug](../../issues) · [Request Feature](../../issues)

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
| `backend/`  | Node.js API server and Telegram bot |

The platform offers role-aware experiences for **patients**, **doctors/therapists**, and **public visitors**. It combines:

- 📅 Appointment booking
- 🩺 Symptom exploration
- 🔐 A personal health vault
- 🤖 AI assistance powered by Google Gemini
- 💬 Conversational access through a Telegram bot

> **Scope note:** This document is derived from the repository structure and module inventory. Exact HTTP routes, schema fields, package versions, and environment variable names live in the source files. Cross-check them during local setup.

---

## ✨ Key Features

| Feature | Description | Key Files |
|---------|-------------|-----------|
| 👥 **Role-based access** | Separate onboarding and dashboards for patients and doctors, enforced on client and server | `SelectRole.jsx`, `PatientDashboard.jsx`, `DoctorDashboard.jsx`, `protectRoute.js` |
| 📅 **Appointment scheduling** | Find a therapist, enter booking details, pick a slot, confirm | `TherapistFinder.jsx`, `BookAppointment.jsx`, `TimeSlot.jsx`, `ConfirmPage.jsx` |
| 🩺 **Symptom checker & AI** | Interactive symptom exploration backed by Gemini | `SymptomChecker.jsx`, `ai.store.js`, `gemini.js`, `symptom.js` |
| 🗄️ **Personal health vault** | Store and manage personal health records | `VaultPage.jsx`, `vault.controller.js`, `vault.model.js` |
| 💬 **Telegram bot** | Conversational access outside the web app | `telegramBot.js` |
| ⏳ **Cold-start UX** | Loaders that give feedback while a sleeping cloud backend wakes up | `BackendConnectionLoader.jsx`, `BackendWakeupLoader.jsx`, `Spinner.jsx` |

---

## 🎯 Problem Statement

Patients and care seekers often juggle fragmented tools for:

- initial symptom guidance,
- finding specialists or therapists,
- scheduling and confirming appointments,
- keeping personal records accessible.

Web portals alone can also feel distant when users want a quick conversational touchpoint, or clear feedback while a cloud backend wakes from idle.

**JeevantaX** brings these needs into one monorepo: a role-aware React client with connection/wake-up loaders and route guards, a Node.js backend, Gemini-backed AI helpers, vault and appointment modules, and a Telegram bot.

---

## 🧰 Tech Stack

| Layer | Technology | Evidence in Repo |
|-------|-----------|------------------|
| **Frontend** | React (JSX) | `frontend/src/App.jsx`, `main.jsx`, `pages/*.jsx` |
| **Build tool** | Vite | `vite.config.js`, `index.html` |
| **Linting** | ESLint | `eslint.config.js` |
| **Styling** | CSS + image assets | `index.css`, `assets/*.jpg` |
| **State** | Client-side stores | `auth.store.js`, `appointment.store.js`, `ai.store.js` |
| **Frontend hosting** | Vercel | `frontend/vercel.json` |
| **Backend** | Node.js | `backend/index.js`, `package.json` |
| **Database** | Configured in `connectDB.js` (`TODO: specify, e.g. MongoDB`) | `backend/db/connectDB.js`, `models/*.model.js` |
| **AI** | Google Gemini | `utils/gemini.js`, `test-gemini.js` |
| **Messaging** | Telegram Bot API | `telegramBot.js` |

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

    subgraph Backend["Backend (backend/)"]
        Entry["Server Entry (index.js)<br/>+ protectRoute.js"]
        Routes["Routes & Controllers<br/>(auth, appointment, vault,<br/>ai, therapist, list)"]
        Utils["Utilities<br/>(gemini.js, symptom.js,<br/>generateTokenAndSetCookie.js)"]
        Bot["Telegram Bot<br/>(telegramBot.js)"]
    end

    subgraph Persistence["Database Layer"]
        DB[("Database via connectDB.js<br/>(User, Appointment, Vault)")]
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
JeevantaX-main/
├── .gitignore
├── README.md
├── backend/
│   ├── index.js                  # Server entry point
│   ├── telegramBot.js            # Telegram bot logic
│   ├── test-gemini.js            # Standalone Gemini test script
│   ├── package.json
│   ├── controllers/
│   │   ├── ai.controller.js
│   │   ├── appointment.controller.js
│   │   ├── auth.controller.js
│   │   ├── list.controller.js
│   │   ├── telegram.controller.js    # placeholder (0 bytes)
│   │   └── vault.controller.js
│   ├── db/
│   │   └── connectDB.js
│   ├── middlewares/
│   │   └── protectRoute.js
│   ├── models/
│   │   ├── appointment.model.js
│   │   ├── user.model.js
│   │   └── vault.model.js
│   ├── routes/
│   │   ├── ai.route.js
│   │   ├── appointment.route.js
│   │   ├── auth.route.js
│   │   ├── list.route.js
│   │   ├── telegram.route.js         # placeholder (0 bytes)
│   │   ├── therapistRoutes.js
│   │   └── vault.route.js
│   └── utils/
│       ├── gemini.js
│       ├── generateTokenAndSetCookie.js
│       └── symptom.js
└── frontend/
    ├── index.html
    ├── vite.config.js
    ├── vercel.json
    ├── eslint.config.js
    ├── package.json
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── index.css
        ├── assets/               # 20 visual assets
        ├── components/
        │   ├── BackendConnectionLoader.jsx
        │   ├── BackendWakeupLoader.jsx
        │   ├── DoctorOnly.jsx
        │   ├── HospitalMap.jsx       # placeholder (0 bytes)
        │   ├── Navbar.jsx
        │   ├── PatientOnly.jsx
        │   ├── ProtectedRoute.jsx
        │   ├── RestrictedRoute.jsx
        │   └── Spinner.jsx
        ├── pages/
        │   ├── PublicHome.jsx · Home.jsx · JeevantaX.jsx
        │   ├── Login.jsx · Signup.jsx · SelectRole.jsx
        │   ├── PatientDashboard.jsx · DoctorDashboard.jsx
        │   ├── TherapistFinder.jsx · BookAppointment.jsx
        │   ├── TimeSlot.jsx · ConfirmPage.jsx
        │   └── SymptomChecker.jsx · VaultPage.jsx
        └── store/
            ├── auth.store.js
            ├── appointment.store.js
            └── ai.store.js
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

The backend follows a modular **route → controller → model → utility** layout.

| Module | Responsibility |
|--------|----------------|
| `index.js` | Initializes the server, connects the DB, registers middleware, mounts routes |
| `db/connectDB.js` | Establishes the database connection |
| `routes/` | `auth`, `appointment`, `vault`, `ai`, `therapistRoutes`, `list`, `telegram` (placeholder) |
| `controllers/` | Business logic for each route module |
| `middlewares/protectRoute.js` | Verifies credentials/tokens before reaching protected controllers |
| `utils/generateTokenAndSetCookie.js` | Generates auth tokens and sets them as cookies |
| `utils/gemini.js` | Google Gemini integration |
| `utils/symptom.js` | Symptom-related helper logic |
| `telegramBot.js` | Telegram bot command/message handling |

---

## 🗃 Database Design

| Model | Entity | Responsibility |
|-------|--------|----------------|
| `user.model.js` | **User** | Account records, credentials, role metadata (patient/doctor) |
| `appointment.model.js` | **Appointment** | Consultations, time slots, booking status; links patients and doctors |
| `vault.model.js` | **Vault** | Personal health record entries owned by users |

```mermaid
erDiagram
    USER ||--o{ APPOINTMENT : "books or conducts"
    USER ||--o{ VAULT : "owns records"
```

> 📝 Exact field names, types, indexes, and references are defined in the model files. `TODO:` add a field-level ER diagram once finalized.

---

## 🔌 API Overview

| Route Module | Controller | Domain | Notes |
|--------------|-----------|--------|-------|
| `auth.route.js` | `auth.controller.js` | Authentication & session | Uses `generateTokenAndSetCookie.js` and `protectRoute.js` |
| `appointment.route.js` | `appointment.controller.js` | Appointments | Booking, slot selection, dashboard views |
| `vault.route.js` | `vault.controller.js` | Health vault | Manage user vault entries |
| `ai.route.js` | `ai.controller.js` | AI & symptoms | Uses `gemini.js` and `symptom.js` |
| `therapistRoutes.js` | handler logic in route file | Therapists / specialists | Powers `TherapistFinder.jsx` |
| `list.route.js` | `list.controller.js` | Catalog / list data | Supplies list data to client views |
| `telegram.route.js` | `telegram.controller.js` | Telegram webhook | Placeholder, bot logic is in `telegramBot.js` |

<details>
<summary><b>Endpoint reference template (fill in from source)</b></summary>

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `TODO` | `TODO` | `TODO` | `TODO` |

</details>

> Exact methods, paths, payloads, and responses are defined in `backend/routes/` and `backend/controllers/`. Consider adding OpenAPI/Swagger docs (see [Roadmap](#-roadmap)).

---

## 🔐 Authentication & Authorization

```mermaid
sequenceDiagram
    participant U as User
    participant FE as React Client
    participant API as Node.js API
    participant MW as protectRoute.js
    participant DB as Database

    U->>FE: Submit login / signup
    FE->>API: Auth request
    API->>DB: Verify / create user
    API-->>FE: Token set via cookie (generateTokenAndSetCookie.js)
    FE->>FE: Update auth.store.js
    U->>FE: Open protected page
    FE->>API: Request with cookie
    API->>MW: Validate token
    MW-->>API: Attach user context
    API-->>FE: Protected data
```

**Backend**
- `generateTokenAndSetCookie.js` issues tokens via cookies after sign-up or login.
- `protectRoute.js` validates the token and attaches the authenticated user before controllers run.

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
4. **AI assistance:** `SymptomChecker.jsx` → `ai.store.js` → `ai.route.js` → `ai.controller.js` → `gemini.js` / `symptom.js`.
5. **Vault:** authenticated users manage records through `VaultPage.jsx` and the vault API.
6. **Telegram:** users interact with the bot implemented in `telegramBot.js`.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended) and npm
- A database instance compatible with `backend/db/connectDB.js`
- A Google Gemini API key
- A Telegram Bot token (only for `telegramBot.js`, from [@BotFather](https://t.me/BotFather))

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/JeevantaX.git
cd JeevantaX
```

### 2. Install dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Configure environment variables

See [Environment Variables](#-environment-variables).

### 4. Run the app

```bash
# Terminal 1: backend
cd backend
node index.js            # or the start/dev script in package.json

# Terminal 2: frontend
cd frontend
npm run dev
```

### Optional scripts

```bash
cd backend
node telegramBot.js      # run the Telegram bot
node test-gemini.js      # verify your Gemini setup
```

### Production build (frontend)

```bash
cd frontend
npm run build
```

---

## 🔑 Environment Variables

`.env` files are git-ignored in the root, `backend/`, and `frontend/`. The variable **names below are placeholders**. Confirm the real names in the source files listed.

**`backend/.env`**

```env
# Server (see backend/index.js)
PORT=5000
NODE_ENV=development

# Database (see backend/db/connectDB.js)
DATABASE_URI=your_database_connection_string

# Auth (see utils/generateTokenAndSetCookie.js, middlewares/protectRoute.js)
JWT_SECRET=your_long_random_secret

# AI (see utils/gemini.js, test-gemini.js)
GEMINI_API_KEY=your_gemini_api_key

# Telegram (see telegramBot.js)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
```

**`frontend/.env`**

```env
# Backend API base URL (see frontend/src/store/*.js)
VITE_API_URL=http://localhost:5000
```

> 🔒 Never commit real secrets. Rotate any key that was ever pushed to Git.

---

## 📸 Screenshots

> `TODO:` replace the placeholders with real screenshots. Store them in `docs/screenshots/` so they don't depend on external hosting such as Google Drive links, which are often blocked from hotlinking.

| Landing Page | Login | Symptom Checker |
|:---:|:---:|:---:|
| ![Landing](docs/screenshots/landing.png) | ![Login](docs/screenshots/login.png) | ![Symptom Checker](docs/screenshots/symptom-checker.png) |

| Booking Flow | Health Vault | Telegram Bot |
|:---:|:---:|:---:|
| ![Booking](docs/screenshots/booking.png) | ![Vault](docs/screenshots/vault.png) | ![Telegram](docs/screenshots/telegram.png) |

Bundled visual assets live in `frontend/src/assets/` (e.g. `bot1.jpg`, `bot2.jpg`, `symptom.jpg`, `therapist.jpg`).

---

## 🗺 Roadmap

- [x] Role-based dashboards for patients and doctors
- [x] Multi-step appointment booking flow
- [x] Gemini-powered AI and symptom checker
- [x] Personal health vault
- [x] Backend cold-start loaders
- [x] Telegram bot (core logic in `telegramBot.js`)
- [ ] Implement `HospitalMap.jsx` (nearby hospital map)
- [ ] Wire up `telegram.route.js` and `telegram.controller.js` (webhook support)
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
| **Bridging web and chat channels** | Telegram bot logic is isolated in `telegramBot.js`, separate from the HTTP routes, while AI utilities (`gemini.js`, `symptom.js`) remain reusable |

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Please run `npm run lint` in `frontend/` before submitting.

---

## ⚠️ Disclaimer

JeevantaX provides informational and organizational tools only. AI-generated and symptom-checker output is **not a medical diagnosis** and is no substitute for professional medical advice. In an emergency, contact your local emergency services.

---

## 👤 Author

**JeevantaX** is a full-stack web and bot monorepo (React/Vite client + Node.js API and Telegram bot).

- **Name:** `TODO`
- **GitHub:** [@your-username](https://github.com/your-username)
- **LinkedIn:** `TODO`
- **Email:** `TODO`

## 📄 License

`TODO:` add a LICENSE file (e.g. MIT) and reference it here.

---

<div align="center">

⭐ If you find this project useful, please consider giving it a star! ⭐

</div>
