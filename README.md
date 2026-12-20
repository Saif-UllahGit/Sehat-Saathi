
# Sehat Saathi AI (صحت ساتھی اے آئی)

**A Multi-Agent Urdu Voice-Based Medication Assistance and Patient Monitoring System**

Sehat Saathi AI helps elderly patients and caregivers manage daily medication routines with:
- Prescription image upload, OCR extraction, and **mandatory human verification** before reminders activate.
- Simple **Urdu and Roman Urdu** translations preserving exact verified medicine names and dosages.
- Recurring medication reminders with **Taken / Skipped / Unconfirmed** tracking.
- Urdu/Roman Urdu **voice assistant** with manual text fallback and uncertainty confirmation guards.
- Duplicate medicine detection and **openFDA** drug-label lookup (never fabricating interactions).
- Privacy-controlled **family/caregiver alerts** where missing confirmations are always labelled **UNCONFIRMED**.
- Daily and weekly adherence reports, interactive charts, and CSV exports.

> **Medical Safety Notice:** Sehat Saathi AI is a medication assistance and monitoring tool only. It is **NOT** a doctor replacement, does **NOT** diagnose conditions, and does **NOT** prescribe or recommend changing/stopping medication. Always verify prescriptions with a qualified doctor or pharmacist.

---

## Architecture Overview

Seven independent Python agents coordinated by `MainCoordinator` (`agents/coordinator.py`):

1. **Prescription Processing Agent** (`agents/prescription_agent.py`)
2. **Urdu Translation Agent** (`agents/translation_agent.py`)
3. **Medicine Reminder Agent** (`agents/reminder_agent.py`)
4. **Patient Voice Assistant Agent** (`agents/voice_assistant_agent.py`)
5. **Medicine Safety Agent** (`agents/medicine_safety_agent.py`)
6. **Family Alert Agent** (`agents/family_alert_agent.py`)
7. **Health Monitoring Agent** (`agents/health_monitoring_agent.py`)
8. 
## Project Structure

```text
sehat-saathi-ai/
├── app.py
├── pytest.ini
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── agents/
│   ├── __init__.py
│   ├── coordinator.py
│   ├── prescription_agent.py
│   ├── translation_agent.py
│   ├── reminder_agent.py
│   ├── voice_assistant_agent.py
│   ├── medicine_safety_agent.py
│   ├── family_alert_agent.py
│   └── health_monitoring_agent.py
├── services/
│   ├── __init__.py
│   ├── groq_service.py
│   ├── ocr_service.py
│   ├── speech_service.py
│   ├── tts_service.py
│   ├── scheduler_service.py
│   ├── notification_service.py
│   └── medicine_database_service.py
├── database/
│   ├── __init__.py
│   ├── db.py
│   ├── schema.sql
│   └── seed_data.py
├── pages/
│   ├── 1_Login.py
│   ├── 2_Patient_Dashboard.py
│   ├── 3_Upload_Prescription.py
│   ├── 4_Medicine_Schedule.py
│   ├── 5_Voice_Assistant.py
│   ├── 6_Family_Dashboard.py
│   ├── 7_Health_Reports.py
│   └── 8_Settings.py
├── utils/
│   ├── __init__.py
│   ├── security.py
│   ├── validators.py
│   ├── helpers.py
│   ├── logger.py
│   └── ui.py
├── uploads/
│   └── .gitkeep
├── tests/
│   ├── test_prescription.py
│   ├── test_translation.py
│   ├── test_reminders.py
│   ├── test_voice.py
│   ├── test_safety.py
│   ├── test_notifications.py
│   └── test_integration.py
└── docs/
    ├── architecture.md
    ├── database_design.md
    ├── project_workflow.md
    └── FINAL_PROJECT_AUDIT.md
```

---

## Local Setup Instructions

### 1. Create and Activate a Virtual Environment

```powershell
cd sehat-saathi-ai
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 3. Initialize Database & Synthetic Demo Data

The Streamlit app auto-initializes the SQLite database and seeds synthetic demo data on first run. You can also run it directly:

```powershell
python -m database.seed_data
```

**Synthetic Demo Accounts (NO real patient data):**
- **Patient:** `patient@example.com` / `DemoUser123`
- **Family Caregiver:** `family@example.com` / `DemoUser123`

### 4. Run the Application

```powershell
streamlit run app.py
```

### 5. Run Automated Tests

Using `pytest` (when installed):
```powershell
pytest -v
```

Or using Python's built-in `unittest` runner:
```powershell
python -m unittest discover -s tests -v
```

---

## External Services Setup & Limits

| Service | Purpose | Account / Key Required? | Free Tier / Cost & Limits | Fallback When Unavailable |
|---|---|---|---|---|
| **Tesseract OCR** | Prescription image OCR | No (local OS binary) | Free & open-source | Manual prescription text paste/entry |
| **Groq API** | LLM Urdu phrasing, structured parsing, Whisper STT | Yes | Free tier available with rate limits; paid tiers for higher volume | Deterministic rule-based parsing & Urdu templates |
| **Groq Whisper STT** | High-accuracy Urdu speech-to-text | Yes | Uses Groq audio transcription quota/rate limits | Google Web Speech fallback or manual text input |
| **SpeechRecognition (Google Web Speech)** | Free audio-to-text | No (internet required) | Unofficial free endpoint with strict rate/length limits | Groq Whisper or manual text input |
| **gTTS** | Urdu MP3 text-to-speech | No (internet required) | Free library; rate-limited | Written Urdu/Roman Urdu responses |
| **openFDA Drug Labeling API** | Trusted drug label warnings & interaction text | Optional | Free API with request limits | Explicitly shows "could not be verified" |
| **Gmail SMTP Email** | Caregiver email alerts | Yes | Personal Gmail sending limits apply | In-app alerts stored locally in SQLite |
| **APScheduler** | Background reminder scheduling | No | Free and open-source; stops when app stops | Manual/refresh overdue scan fallback |

---

## Known Limitations

- **OCR requires local Tesseract binary:** Without Tesseract installed, prescription image upload falls back cleanly to manual text paste/entry plus structured extraction and human verification.
- **No live real-world credentials included:** External integrations operate in fallback or in-app modes until configured.
- **In-process scheduler:** APScheduler stops whenever the Python/Streamlit process stops or sleeps.
- **Python version warnings:** Some dependencies may produce compatibility warnings. Using a dedicated virtual environment avoids conflicts.
- **Shared alert read flag:** Marking an alert as read in the Family Dashboard updates the shared patient alert record rather than per-caregiver.
- **Browser audio and microphone permissions:** Live recording requires browser microphone permission and HTTPS (or localhost).

---

## Deployment Notes & Production Caveat

You can deploy the UI to **Streamlit Community Cloud** for demos and testing:

1. Push repository to GitHub.
2. Ensure private credentials and database files are NOT committed.
3. Connect the repository in Streamlit Community Cloud with main file `app.py`.
4. Add required secrets through Streamlit Secrets Manager.

> **Important Limitation:** Streamlit Community Cloud sleeps inactive apps and resets ephemeral storage. **Do NOT rely on a sleeping Streamlit app for real-life medication reminders.** For production healthcare use, run an always-on backend worker with persistent storage, scheduling, backups, uptime monitoring, and proper email/SMS gateways.

---

## GitHub Backup Commands

```powershell
git init
git add .
git status
git commit -m "Initial implementation of Sehat Saathi AI"
git branch -M main
git remote add origin https://github.com/<your-username>/sehat-saathi-ai.git
git push -u origin main
```

---

## Five-Member Team Module Ownership

| Member | Module Scope | Primary Files |
|---|---|---|
| **Member 1 – Lead & Integration** | Main app, UI, Coordinator, Docs, Deployment | `app.py`, `utils/ui.py`, `agents/coordinator.py`, `README.md` |
| **Member 2 – Prescription & Translation** | OCR, Extraction, Verification, Urdu Translation | `agents/prescription_agent.py`, `agents/translation_agent.py`, `services/ocr_service.py`, `pages/3_Upload_Prescription.py` |
| **Member 3 – Voice & Reminders** | Voice Assistant, STT/TTS, Reminder Scheduling | `agents/voice_assistant_agent.py`, `agents/reminder_agent.py`, `services/speech_service.py`, `services/tts_service.py`, `services/scheduler_service.py`, `pages/4_Medicine_Schedule.py`, `pages/5_Voice_Assistant.py` |
| **Member 4 – Database & Safety** | SQLite Schema, CRUD, Drug Safety Checks | `database/*`, `agents/medicine_safety_agent.py`, `services/medicine_database_service.py` |
| **Member 5 – Family Alerts & Reports** | Caregiver Alerts, Notifications, Adherence Reports | `agents/family_alert_agent.py`, `agents/health_monitoring_agent.py`, `services/notification_service.py`, `pages/6_Family_Dashboard.py`, `pages/7_Health_Reports.py` |
