# CareLine — Neural OPD Triage, Role-Based Clinical Portal & Live Queue System (HC-01)

> **Hackathon Notice:** Built for **ZENITH ’26 (HC-01 — OPD Triage Assistant for an Overloaded Government Hospital)** using synthetic data only. Clinician-assisting prototype with human-in-the-loop override—not for clinical use.

## Overview

**CareLine** combines a calibrated multilingual cross-modal AI triage engine with a full-screen, role-scoped hospital web application backed by SQLite (WAL) and a live multi-sheet Excel (`.xlsx`) workbook:

1. **Multilingual Cross-Modal Triage Engine (`FULL_CODE/triage_core/neural.py`, `pipeline.py`, `decision.py`)**:
   - Encodes English, Hinglish, and Devanagari chief complaints using an offline Multilingual Transformer (`paraphrase-multilingual-MiniLM-L12-v2`) alongside subword/clinical features and vitals/medications.
   - Detects cross-modal text-vs-physiology mismatches (e.g., silent chest ischaemia described as `"gas"`) and minimizes `evaluate.py`'s `20×` missed-emergency penalty under a controlled `ABSTAIN` nurse-bandwidth cap.
2. **Vitals Sanitizer & Deterministic Section-8 Safety Floor (`FULL_CODE/triage_core/rules.py`)**:
   - Automatically repairs `BP 0/0`, swapped `SBP/DBP`, and Fahrenheit-in-Celsius (`96°F → 35.6°C`) anomalies, while distinguishing missing infant BP (`< 2y`) from missing adult vitals.
   - Enforces deterministic Section-8 escalation thresholds plus longitudinal repeat-patient medical history escalation.
3. **CareLine 3-Role Web Portal (`FULL_CODE/app.py`, `db.py`)**:
   - **Game-Style Intro Splash (`CareLine`)** transitioning into a **3-Role Login Portal** (`Doctor`, `Nurse`, `Patient`):
     - **Doctor Portal:** Strictly scoped to **only** the patients allotted to or treated by the logged-in doctor, with vitals rectification (`evaluate.py` penalty execution), clinician override logs, and diagnostic inspection.
     - **Nurse Triage Station:** Full 9-section OPD floor monitor (`Active Alerts` with two-tone Ambulance Hi-Lo Siren, `2 Screening Doctors`, `Waiting Queue`, `18 Affiliated Specialists`, `Patient Intake & History Lookup`, `Triage Audit`, `30,327-Visit Queue Simulation`, `Overrides`, `Rectifications`).
     - **Patient Health Portal:** Strictly scoped to that patient's live OPD token and **collapsed-by-default** accordions for **Lab Reports**, **Diagnostic Scans**, **X-Rays**, **ECGs**, and **Past Consultations**.
4. **Live Excel (.xlsx) & SQLite Database (`FULL_CODE/triage_core/db.py`)**:
   - Every triage intake, rectification, alert acknowledgment, override, and diagnostic report syncs live to a multi-sheet Excel workbook (`/excel`).

## Repository Structure

```text
├── README.md
├── .gitignore
├── submission/
│   └── H1_predictions.csv
└── FULL_CODE/
    ├── requirements.txt
    ├── Procfile
    ├── train.py
    ├── predict.py
    ├── app.py
    ├── triage_core/
    │   ├── __init__.py
    │   ├── rules.py
    │   ├── text_meds.py
    │   ├── neural.py
    │   ├── decision.py
    │   ├── queue_sim.py
    │   ├── pipeline.py
    │   └── db.py
    └── tests/
        └── test_careline.py
```

## How to Run

1. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS: source .venv/bin/activate
   pip install -r FULL_CODE/requirements.txt
   ```
2. **Run automated tests:**
   ```bash
   python -m unittest discover -s FULL_CODE/tests -v
   ```
3. **Train / calibrate model and generate predictions** *(requires organizer `data/` CSV files in repo root)*:
   ```bash
   python FULL_CODE/train.py
   python FULL_CODE/predict.py
   ```
4. **Launch the CareLine Web Application:**
   ```bash
   python FULL_CODE/app.py
   ```
   Or via Uvicorn:
   ```bash
   uvicorn FULL_CODE.app:app --host 0.0.0.0 --port 8000
   ```
   Open `http://127.0.0.1:8000` in your browser (Excel database viewer at `http://127.0.0.1:8000/excel`).

   **Demo Login Accounts** (synthetic prototype data only; demo PIN: `careline`):
   - **Doctor:** `DOC-03` (`Dr. K. Reddy`), `DOC-16` (`Dr. B. Chatterjee`), `DOC-01` (`Dr. A. Verma`)
   - **Nurse:** `NUR-01` (`Nurse Ananya Menon`), `NUR-02` (`Nurse Rohit Verma`)
   - **Patient:** `PAT-1001` (`Ramesh Sharma`), `PAT-1002` (`Priya Nair`)
