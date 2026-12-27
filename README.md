# Enigma: The Cognitive Test (SmartIQ)

**Enigma** is a full-stack web application that evaluates users across four dimensions of intelligence—**IQ (Cognitive), EQ (Emotional), SQ (Spiritual/Stoic), and AQ (Adaptability)**—on a simple **0–100% scale**, generates AI-powered feedback with **Groq** (and deterministic fallback), and includes an interactive **Cognitive Gym** for daily mental training.

> **Disclaimer:** Enigma is an educational self-awareness, reflection, and mental-training tool. It is **not** a clinical, medical, or psychiatric diagnosis.

---

## Core Features

- **4D Intelligence Assessment (40 Questions):** Samples 10 random questions per category (IQ, EQ, SQ, AQ) from an 80-question bank (adapted from **IPIP / Big Five** personality frameworks with reverse-scored items, and **Cattell-Horn-Carroll (CHC)** cognitive reasoning models).
- **Individual Domain Quizzes:** Dedicated 10-question quizzes for **IQ**, **EQ**, **SQ**, and **AQ**.
- **Anti-Cheat & Secure Scoring:**
  - `GET /api/assessment/start` strips `correct_answer` and `is_reverse` on the backend and shuffles IQ options.
  - 45-second countdown timer per question (auto-submits `null` on timeout).
  - Tab-switch detection warning (`AntiCheatAlert`) and server-side logging.
- **Unified 0–100% Scale & Tiers:**
  - `0–39%`: Developing | `40–64%`: Balanced | `65–84%`: Proficient | `85–100%`: Exceptional
  - Reverse scoring for negatively keyed Likert statements (`points = 6 - answer`).
  - Balance classification (`Well-Rounded Generalist` if spread ≤ 20%, else `Spiky Specialist`).
- **Dual-Layer AI Insights (Groq + Deterministic Fallback):**
  - Generates an archetype title, overall summary, per-category insights, and 3 daily habits via **Groq API** (`response_format={"type": "json_object"}`, 6s timeout).
  - Automatically falls back to deterministic Python templates if Groq is rate-limited, offline, or times out.
- **Enigma AI Coach Chatbot:** Floating chat assistant (`POST /api/chat`) giving concise, score-aware tips with local fallback.
- **Interactive Cognitive Gym:** Speed Logic Duel, Neural Focus Pomodoro timer, 4-4-4-4 Box Breathing, and Stroop Color Clash.
- **Role-Protected Admin Console:** Supabase Auth + JWT verification + RBAC (`role = 'admin'`) for live platform metrics and full Question Bank CRUD.

---

## Tech Stack

- **Frontend (Vercel):** React 18, Vite 5, Tailwind CSS 3, Recharts, Lucide React, Canvas Confetti, `@supabase/supabase-js`
- **Backend (Render):** Python 3.11, FastAPI, Uvicorn, Pydantic, SQLAlchemy, `psycopg2-binary`, `python-jose`, `supabase`, `groq`, `python-dotenv`
- **Database & Auth:** Supabase (**PostgreSQL** + **Auth** + RLS) with automatic local **SQLite** (`smartiq.db`) fallback
- **AI Engine:** Groq Cloud API with multi-model fallback rotation and deterministic Python engine

---

## Architecture

```text
  [ React + Vite + Tailwind (Vercel) ]
    ├── Supabase Auth (Login / Signup / JWT)
    └── api.js (fetch + timeouts + offline fallback)
              │
              │ HTTP / JSON (CORS + Bearer Token)
              ▼
  [ Python FastAPI Server (Render) ]
    ├── auth.py      → Verifies JWT & Admin RBAC
    ├── main.py      → Scoring math, REST APIs, Groq AI
    └── database.py  → SQLAlchemy pool / SQLite fallback
              │
      ┌───────┴────────┐
      ▼                ▼
[ PostgreSQL ]     [ Groq Cloud LLM ]
 (Supabase)         (6s timeout, JSON mode)
   ↓ fallback         ↓ fallback
[ SQLite ]         [ Deterministic Python ]
 (smartiq.db)       (Always returns valid JSON)
```
---

## Project Structure

```text
Enigma/
├── README.md
├── scripts/
│   └── sync_question_banks.js
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vercel.json
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── api.js
│       ├── supabaseClient.js
│       ├── index.css
│       ├── context/AuthContext.jsx
│       ├── data/
│       │   ├── assessmentBank.json
│       │   └── fallbackQuestions.js
│       ├── components/
│       │   ├── AntiCheatAlert.jsx
│       │   ├── AuthModal.jsx
│       │   ├── IntelligenceChatbot.jsx
│       │   ├── Navbar.jsx
│       │   ├── PerformanceChart.jsx
│       │   ├── ScoreSpectrumRuler.jsx
│       │   └── Timer.jsx
│       └── pages/
│           ├── PublicLanding.jsx
│           ├── Home.jsx
│           ├── AssessmentRunner.jsx
│           ├── IQQuiz.jsx
│           ├── EQQuiz.jsx
│           ├── SQQuiz.jsx
│           ├── AQQuiz.jsx
│           ├── Results.jsx
│           ├── CognitiveGym.jsx
│           └── Admin.jsx
└── backend/
    ├── main.py
    ├── database.py
    ├── auth.py
    ├── questions_seed.py
    ├── assessment_bank.json
    ├── seed_assessment.py
    ├── supabase_assessment_migration.sql
    ├── supabase_sync_questions.sql
    ├── smartiq.db
    ├── requirements.txt
    ├── runtime.txt
    └── .env.example
```
---

## Main API Endpoints

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` / `HEAD` | `/` | Public | Health check (DB mode & Groq status) |
| `GET` | `/api/auth/me` | User | Current user profile & RBAC role |
| `GET` | `/api/questions` | Public | Random questions for `IQ`, `EQ`, `SQ`, or `AQ` |
| `POST` | `/api/analyze` | Public | Individual/combined quiz analysis & DB save |
| `GET` | `/api/assessment/start` | Public | 40 random questions (answers stripped, IQ shuffled) |
| `POST` | `/api/assessment/submit` | Public | Server-side scoring + Groq/fallback report + DB save |
| `POST` | `/api/chat` | Public | Enigma AI Coach chatbot |
| `GET` | `/api/admin/questions` | Admin | Fetch full master question bank |
| `POST` | `/api/admin/questions` | Admin | Add a new question |
| `PUT` | `/api/admin/questions/{id}` | Admin | Update an existing question |
| `DELETE` | `/api/admin/questions/{id}` | Admin | Delete a question |
| `GET` | `/api/admin/stats` | Admin | Aggregated platform metrics |
| `POST` | `/api/admin/questions/reset-seed` | Admin | Reset question pool to the 80 approved items |

Interactive Swagger API docs are available at **`http://127.0.0.1:8000/docs`**.

---

## Local Development Setup

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+ (tested with 3.11)
- VS Code (recommended)

### 1. Run Backend (FastAPI)
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env   # Fill in DATABASE_URL, GROQ_API_KEY, Supabase keys
uvicorn main:app --reload --port 8000
```
*(If `DATABASE_URL` is empty, the backend automatically uses local `smartiq.db` SQLite.)*

### 2. Run Frontend (React + Vite)
In a second terminal:
```powershell
cd frontend
npm install
npm run dev
```
Open **`http://localhost:5173`** in your browser.

For local backend testing, set `VITE_API_BASE_URL=http://127.0.0.1:8000` in `frontend/.env` alongside `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

---

## Deployment

- **Backend (Render):** Root directory `backend`, Python `3.11.0` (`runtime.txt`), install `requirements.txt`, start with `uvicorn main:app --host 0.0.0.0 --port $PORT`. Add backend environment variables in Render dashboard.
- **Frontend (Vercel):** Root directory `frontend`, framework Vite, SPA rewrites handled by `vercel.json`. Add `VITE_*` environment variables in Vercel dashboard.
- **Database & Auth (Supabase):** Run `backend/supabase_assessment_migration.sql` in the Supabase SQL Editor to create tables and seed the 80 questions.

---

## Author

- **Sumit Chauhan** (USN: `U18GH24S0048`)
- BCA 5th Semester, Department of Computer Science
- Seshadripuram College, Bengaluru-20 (Dr. Manmohan Singh Bengaluru City University)
- Guide: **Mrs. Sujatha P V**, Assistant Professor
