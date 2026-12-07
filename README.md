<div align="center">

  <img src="./assets/banner.svg" width="100%" alt="AIHC Digital Hospital — AI Healthcare Case-Taking System" />

  <p>
    <a href="https://aihc-eight.vercel.app"><strong>Live Demo</strong></a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#api-documentation">API Reference</a> ·
    <a href="#local-setup">Setup</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React_18-172B2A?style=flat-square&logo=react&logoColor=F7F5F0" alt="React 18" />
    <img src="https://img.shields.io/badge/TypeScript-172B2A?style=flat-square&logo=typescript&logoColor=F7F5F0" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-172B2A?style=flat-square&logo=tailwindcss&logoColor=F7F5F0" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/FastAPI-6D9990?style=flat-square&logo=fastapi&logoColor=172B2A" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Python_3.12-6D9990?style=flat-square&logo=python&logoColor=172B2A" alt="Python 3.12" />
    <img src="https://img.shields.io/badge/PostgreSQL_%7C_SQLite-172B2A?style=flat-square&logo=postgresql&logoColor=F7F5F0" alt="PostgreSQL and SQLite" />
  </p>

</div>

---

## Overview

**AIHC Digital Hospital** is a full-stack, multilingual healthcare pre-consultation and clinical support system built for the Ministry of Ayush problem statement (**SIH26047**). It combines an adaptive AI case-taking engine, deterministic red-flag emergency detection, lab report OCR summarization, and role-based OPD workflows into a single accessible web application.

### Problem Statement

Outpatient departments frequently face three interconnected bottlenecks:
1. **Repetitive manual intake** consumes consultation time that clinicians need for diagnosis and care.
2. **Language and literacy barriers** make it difficult for patients to describe symptom progression and timelines accurately in English.
3. **Delayed red-flag triage** risks leaving critical presentations waiting in standard OPD queues, while traditional AYUSH frameworks (Ayurveda, Siddha, Unani, Yoga & Naturopathy) are rarely supported alongside modern allopathic workflows.

---

## Preview

<div align="center">
  <img src="./assets/preview.png" width="85%" alt="AIHC Digital Hospital Sign-In Portal and Smart Kiosk" />
</div>

**Live Deployment:** [https://aihc-eight.vercel.app](https://aihc-eight.vercel.app)

---

## Key Features

* **Four Strict Role Portals (Zero Admin):** Dedicated dashboards and JWT-protected boundaries for **Patient**, **Doctor**, **Nurse**, and **Lab Technician**.
* **AYUSH & Allopathy Integration:** Supports Ayurveda, Siddha, Unani, Yoga & Naturopathy, and Allopathy case-taking workflows.
* **Adaptive AI Pre-Consultation:** Dynamic 4-step branching engine backed by a structured clinical dataset (`backend/app/data/AYUSH_Adaptive_PreConsultation_1875.csv`) with consultation cycle reset support.
* **Interactive Body Map:** Anatomical front/back region selection paired with visual 1–10 pain intensity scoring.
* **Lab Report OCR & Summarizer:** Extracts parameters from uploaded PDFs/images (`PyPDF` + `Pillow`), validates medical keywords, prevents duplicate uploads, compares values against biological reference ranges (CBC, Diabetic, LFT, RFT, Lipid, Thyroid), and generates summaries in **English**, **Tamil**, and **Hindi**.
* **Emergency 108 Red-Flag Detection:** Real-time symptom screening and nurse/doctor acknowledgment workflow for cardiac, respiratory, neurological, and hemorrhagic emergencies.
* **Medicine Reminders & Adherence:** Patient medication schedules with adherence tracking.
* **DPDP Act (2023) Audit Logging:** Immutable audit log service and consent-aware data boundaries aligned conceptually with ABDM / ABHA workflows.

---

## Architecture

For a deeper technical breakdown of the clinical engines, database schema, and compliance design, see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

```mermaid
flowchart TD
    Client["React 18 + TypeScript + Tailwind CSS\n(EN / TA / HI · Voice Input · Body Map)"]
    API["FastAPI Backend (/api/v1)\nJWT Auth · Pydantic v2 · Async SQLAlchemy"]
    AI["AI & Clinical Engines\nPre-Consultation · Emergency Detector · Report Summarizer"]
    OCR["OCR Pipeline\nPyPDF · Pillow · Reference Ranges"]
    DB["PostgreSQL (Primary)\nSQLite aihc.db (Automatic Fallback)"]

    Client -->|REST JSON + Bearer JWT| API
    API --> AI
    API --> OCR
    API --> DB
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, Web Speech API |
| **Backend** | FastAPI, Uvicorn, Pydantic v2, Async SQLAlchemy |
| **Security & Auth** | PyJWT (Bearer tokens), Passlib / PBKDF2-HMAC-SHA256 |
| **AI & Document Processing** | Python, Scikit-learn, Pandas, NumPy, PyPDF, Pillow |
| **Database** | PostgreSQL (`asyncpg`) with automatic SQLite (`aiosqlite`) fallback |

---

## Project Structure

```text
AIHC/
├── assets/                          # README banner and preview screenshot
├── docs/
│   └── ARCHITECTURE.md              # Detailed architecture and clinical reference
├── backend/
│   ├── app/
│   │   ├── ai/                      # emergency_detector, pre_consultation, report_summarizer
│   │   ├── api/v1/                  # FastAPI routers (auth, preconsultation, ocr, emergency, etc.)
│   │   ├── core/                    # JWT & password hashing security utilities
│   │   ├── data/                    # AYUSH pre-consultation dataset
│   │   ├── database/                # Async engine, session management, demo seeder
│   │   ├── models/                  # SQLAlchemy ORM models
│   │   ├── ocr/                     # PDF/image parameter extraction & reference intervals
│   │   ├── schemas/                 # Pydantic request/response schemas
│   │   ├── config.py                # Environment settings
│   │   └── main.py                  # FastAPI app, lifespan, CORS, router mounting
│   ├── .env.example                 # Environment variable template
│   ├── requirements.txt             # Python dependencies
│   └── run.py                       # Backend entry point (port 8000)
├── frontend/                        # React 18 + TypeScript + Vite client
├── package.json                     # Root scripts for unified startup and builds
├── start.py                         # Concurrent backend + frontend launcher
└── README.md
```

---

## Local Setup

### Prerequisites
* **Python 3.12+**
* **Node.js 18+ (LTS)** and **npm**
* *(Optional)* **PostgreSQL** — if not running locally, the backend automatically falls back to local SQLite (`aihc.db`).

### 1. Clone and Configure Environment

```bash
git clone https://github.com/Karthikaraja-ai/AIHC.git
cd AIHC
```

Copy the environment template and set a secure `SECRET_KEY`:

```bash
cp backend/.env.example backend/.env
```

### 2. Install Dependencies

```bash
pip install -r backend/requirements.txt
npm --prefix frontend install
```

### 3. Run the Application

**Option A — Unified Launcher (recommended):**
```bash
python start.py
```

**Option B — Separate Terminals:**
```bash
# Terminal 1: FastAPI backend (http://localhost:8000)
python backend/run.py

# Terminal 2: Vite frontend (http://localhost:3000)
npm run dev
```

* **Swagger UI:** `http://localhost:8000/docs`
* **ReDoc:** `http://localhost:8000/redoc`

### 4. Production Build

```bash
npm run build
```

---

## Environment Configuration

Configured via `backend/.env` (see [`backend/.env.example`](./backend/.env.example)):

| Variable | Description | Example / Default |
|---|---|---|
| `PROJECT_NAME` | Application title | `AI Healthcare Case-Taking System` |
| `API_V1_STR` | API version prefix | `/api/v1` |
| `SECRET_KEY` | JWT signing secret | `replace-with-a-secure-random-secret-key` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime in minutes | `1440` |
| `DATABASE_URL` | Primary async PostgreSQL URL | `postgresql+asyncpg://postgres:your_password@localhost:5432/aihc_db` |
| `SQLITE_FALLBACK_URL` | Fallback async SQLite URL | `sqlite+aiosqlite:///./aihc.db` |
| `CORS_ORIGINS` | Allowed frontend origins | `http://localhost:3000,http://localhost:5173` |
| `UPLOAD_DIR` | Directory for uploaded reports | `./uploads` |

---

## API Documentation

All endpoints are mounted under `/api/v1` and documented interactively at `/docs`:

| Module | Prefix | Endpoints |
|---|---|---|
| **Auth** | `/auth` | `POST /login`, `POST /register`, `GET /me` |
| **Pre-Consultation** | `/preconsultation` | `POST /start`, `POST /answer`, `GET /{session_id}`, `POST /{session_id}/complete`, `GET /dataset/stats` |
| **AI Assistant** | `/ai` | `POST /next-question`, `POST /submit-answer`, `POST /generate-summary`, `GET /summaries/{patient_id}` |
| **OCR & Reports** | `/ocr` | `GET /reports`, `GET /reports/{report_id}`, `POST /process`, `PUT /reports/{report_id}/verify`, `DELETE /reports/{report_id}` |
| **Emergency** | `/emergency` | `GET /alerts`, `POST /trigger`, `PUT /alerts/{alert_id}/acknowledge` |
| **Patients** | `/patients` | `GET /`, `GET /{patient_id}`, `PUT /{patient_id}` |
| **Appointments** | `/appointments` | `GET /`, `POST /`, `PUT /{appointment_id}`, `POST /{appointment_id}/reset-cycle` |
| **Doctors** | `/doctors` | `GET /`, `GET /{doctor_id}`, `GET /{doctor_id}/queue` |
| **Nurses** | `/nurses` | `GET /vitals/{patient_id}`, `POST /vitals`, `GET /assignments/{nurse_id}`, `POST /assignments` |
| **Lab** | `/lab` | `GET /samples`, `POST /samples`, `PUT /samples/{sample_id}` |
| **Prescriptions** | `/prescriptions` | `GET /`, `POST /` |
| **Reminders** | `/reminders` | `GET /`, `POST /`, `PUT /{reminder_id}/status`, `POST /{reminder_id}/adherence`, `DELETE /{reminder_id}` |
| **Audit (DPDP)** | `/audit` | `GET /logs`, `POST /logs` |

---

## Demo Accounts

All seeded demo accounts share the password `Demo@123`:

| Role | Unique ID | Name | Department / Specialization |
| :--- | :--- | :--- | :--- |
| **PATIENT** | `PAT-0001` | Kavitha Raman | General OPD (Ayurveda preferred) |
| **PATIENT** | `PAT-0002` | Muthukumar S | Cardiology / Hypertension |
| **DOCTOR** | `DOC-0001` | Dr. A. Sundaram (MD) | Senior Physician & Internal Medicine |
| **DOCTOR** | `DOC-0002` | Dr. Priya Natarajan (DM) | Interventional Cardiology |
| **DOCTOR** | `DOC-0003` | Dr. B. Ramanathan (BAMS) | Panchakarma & Ayurvedic Kayachikitsa |
| **NURSE** | `NUR-0001` | Nurse Deepa V | OPD Triage & Emergency Assessment |
| **NURSE** | `NUR-0002` | Nurse Anitha M | AYUSH & Inpatient Ward |
| **LAB TECH** | `LAB-0001` | Suresh K (Lab Tech) | Clinical Biochemistry & Hematology |
| **LAB TECH** | `LAB-0002` | Lakshmi Narayan (Lab Tech) | Pathology & Microbiology |
