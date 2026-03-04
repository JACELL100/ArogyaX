# ArogyaX

ArogyaX is a full-stack AI-powered healthcare platform built with Django. It brings together cancer detection, personalized treatment planning, clinical decision support, doctor–patient consultations, prescription management, insurance, and more — all in a single unified system.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Server](#running-the-server)
- [Modules](#modules)
- [Blockchain Integration](#blockchain-integration)
- [Contributing](#contributing)

---

## Features

- **AI Cancer Detection** — Upload X-Ray, CT, MRI, biopsy, or ultrasound images for tumor detection, staging, and genomic profiling using YOLOv8, OpenCV, and Groq LLM.
- **Personalized Treatment Planning** — AI-generated treatment plans tailored to patient cancer type, stage, and genetic profile.
- **Clinical Decision Support** — Doctor-focused dashboard with AI confidence scores, explainable AI (XAI) insights, tumor board sessions, and drug toxicity prediction.
- **Medical Chatbot** — Context-aware AI chatbot powered by Groq (Llama 3.3 70B) with full patient medical history integration.
- **Medicine Identifier** — Identify medicines from images using EasyOCR, PaddleOCR, and Groq AI.
- **Doctor–Patient Consultations** — Book, manage, and conduct video consultations (Agora WebRTC) with prescription generation and PDF export.
- **Blockchain Prescriptions** — Prescriptions hashed and verified on the Ethereum Sepolia testnet; QR-code access logged via smart contracts.
- **Patient Portal** — Symptom logging, side-effect tracking, treatment timeline, health alerts, and gamification (badges, health challenges, leaderboards).
- **Voice Assistant** — In-app voice assistant for hands-free navigation and medical queries.
- **Insurance & Government Schemes** — Browse, compare, and apply for health insurance policies and government schemes.
- **Telegram Notifications** — Real-time health alerts and appointment reminders via Telegram bot.
- **Offline Sync** — Patient data syncs offline-first for low-connectivity environments.
- **QR Code Patient Access** — Secure, time-limited QR codes for patient emergency access.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Django 6.0, Django REST Framework |
| Database | SQLite (dev) / Supabase PostgreSQL (prod) |
| AI / ML | Groq API (Llama 3.3 70B), YOLOv8, OpenCV, EasyOCR, PaddleOCR |
| Blockchain | Ethereum Sepolia (Web3.py via Alchemy) |
| Storage | Supabase Storage / Local FileSystem |
| Video Calls | Agora RTC |
| Payments | Razorpay |
| Notifications | Telegram Bot API, Gmail SMTP |
| Auth | Custom Django User Model + Supabase Auth |
| Frontend | Django Templates, HTML/CSS/JS |

---

## Project Structure

```
ArogyaX/
├── authentication/          # User auth, patient/doctor profiles, QR codes, voice assistant
├── cancer_detection/        # Cancer image analysis, treatment planning, genomics, histopathology
├── cancer_treatment_system/ # Django project settings, URLs, WSGI/ASGI
├── clinical_decision_support/ # AI confidence, XAI, tumor board, toxicity prediction
├── medical_chatbot/         # Groq-powered medical chatbot
├── medicine_identifier/     # OCR-based medicine identification
├── patient_portal/          # Symptom logs, consultations, prescriptions, gamification
├── blockchain/              # Smart contract interaction (prescription & QR verification)
├── Insurance_SIP/           # Insurance policies and government scheme discovery
├── templates/               # Shared HTML templates
├── utils/                   # Shared utility functions
├── manage.py
├── requirements.txt
└── yolov8n.pt               # YOLOv8 model weights
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- pip
- Git
- (Optional) A Supabase project for production database and storage
- (Optional) Alchemy account for blockchain features

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/ArogyaX.git
   cd ArogyaX
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Apply migrations**

   ```bash
   python manage.py migrate
   ```

5. **Create a superuser**

   ```bash
   python manage.py createsuperuser
   ```

### Environment Variables

Create a `.env` file in the project root. The following variables are supported:

```env
# Database (leave unset to use SQLite locally)
USE_LOCAL_DB=true
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=your_db_password
DB_HOST=your_supabase_host
DB_PORT=5432

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_anon_key
SUPABASE_SERVICE_KEY=your_service_key
SUPABASE_STORAGE_BUCKET=media

# Groq AI
GROQ_API_KEY=your_groq_api_key

# Blockchain (Ethereum Sepolia)
ALCHEMY_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/your_key
BLOCKCHAIN_PRIVATE_KEY=your_wallet_private_key
BLOCKCHAIN_CONTRACT_ADDRESS=deployed_medical_access_logger_address
PRESCRIPTION_CONTRACT_ADDRESS=deployed_prescription_verifier_address
BLOCKCHAIN_ENABLED=True

# Email (Gmail SMTP)
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_app_password

# Telegram Bot
TELEGRAM_BOT_TOKEN=your_telegram_bot_token

# Razorpay
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret

# Agora Video
AGORA_APP_ID=your_agora_app_id
AGORA_APP_CERTIFICATE=your_agora_certificate

# Site
SITE_URL=http://localhost:8000
```

### Running the Server

```bash
python manage.py runserver
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Modules

### `authentication`
Handles patient and doctor registration, login, profile management, QR code generation/scanning, and an in-app voice assistant for hands-free navigation.

### `cancer_detection`
Core AI engine for cancer analysis:
- Accepts X-Ray, CT, MRI, ultrasound, and biopsy images
- Detects tumors, estimates stage, size, and location
- Integrates genomic profiles and comorbidities
- Generates AI-driven personalized treatment plans
- Includes evidence-based recommendations and outcome prediction

### `clinical_decision_support`
Doctor-only dashboard featuring:
- AI confidence metadata per diagnosis
- Explainable AI (XAI) reasoning breakdowns
- Multi-doctor tumor board sessions with audit logs
- Drug toxicity and side-effect prediction
- Patient symptom monitoring for doctors

### `patient_portal`
Patient-facing portal including:
- Daily/weekly symptom and side-effect logging
- Treatment timeline and explanations
- Health alerts and notification preferences
- Gamification: badges, health challenges, and leaderboards
- Offline-first sync for low-connectivity areas

### `medical_chatbot`
Context-aware AI assistant that loads the patient's full medical history (diagnoses, treatment plans, prescriptions, symptoms) as context before each conversation, powered by Groq's Llama 3.3 70B model.

### `medicine_identifier`
Identifies medicines from photos using a multi-stage pipeline: EasyOCR and PaddleOCR for text extraction, OpenCV for image preprocessing, and Groq LLM for drug information lookup.

### `patient_portal` — Consultations & Prescriptions
- Patients can browse doctors and book consultations
- Video consultations via Agora WebRTC
- Doctors issue digital prescriptions with PDF generation
- Prescriptions are SHA-256 hashed and registered on Ethereum

### `blockchain`
Interacts with two Ethereum smart contracts on the Sepolia testnet:
- **MedicalAccessLogger** — logs every QR code scan with timestamp and accessor identity
- **PrescriptionVerifier** — stores and verifies prescription PDF hashes on-chain

### `Insurance_SIP`
Allows users to discover and apply for:
- Government health insurance schemes (eligibility check, online application)
- Private health, life, accident, family, and senior citizen insurance policies

---

## Blockchain Integration

ArogyaX uses Ethereum (Sepolia testnet) via Alchemy and Web3.py for:

1. **Prescription Integrity** — When a doctor issues a prescription, the PDF is hashed (SHA-256) and the hash is submitted to the `PrescriptionVerifier` smart contract. Anyone can verify authenticity by comparing the hash on-chain.

2. **QR Access Audit Trail** — Every time a patient QR code is scanned, the access event is recorded on-chain via the `MedicalAccessLogger` contract, creating a tamper-proof audit log.

Smart contract source files and ABIs are located in the `blockchain/` directory.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

> **Disclaimer:** ArogyaX is intended as a research and educational platform. AI-generated analyses and treatment suggestions should not replace professional medical advice, diagnosis, or treatment.
