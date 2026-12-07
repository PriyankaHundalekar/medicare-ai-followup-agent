# MediCare AI Follow-Up Agent

## Overview

This project is a prototype AI-powered follow-up assistant for outpatient care coordination. It reads a patient CSV, summarizes data quality and exploratory findings, and uses an LLM with function-calling tools to review patient records and draft follow-up priorities.

The notebook demonstrates:

1. Data loading, inspection, and exploratory analysis.
2. Python tools for retrieving patient records and filtering by missed appointments or selected risk signals.
3. An LLM-driven tool-calling loop using the Groq API.
4. A single-patient risk summary and care-coordination suggestions.
5. A missed-appointment report with one priority per patient and a programmatic completeness check.

This is an educational prototype, not a medical device or a substitute for clinical judgment.

## Project files

Keep the notebook and its CSV input in the same directory:

| File | Purpose |
|---|---|
| `medicare_followup_agent.ipynb` | Main notebook; run this from top to bottom. |
| `patient_data.csv` | Patient dataset read by the notebook. |
| `requirements.txt` | Python package dependencies. |
| `.env` | Local API-key configuration; do not share or submit this file. |
| `MediCare_UseCase.pdf` | Project/use-case reference. |
| `Instructions.txt` | Assignment requirements. |

The notebook reads `patient_data.csv` using a relative path. Start Jupyter or VS Code with the project directory as the working folder.

## Requirements

- Python with support for the packages listed in `requirements.txt`.
- Jupyter support in VS Code or another Jupyter environment.
- A Groq API key available locally when running the LLM cells.
- Internet access for the Groq API calls.

The current notebook uses the Groq Python client with model `openai/gpt-oss-120b`.

## Setup on Windows

Open PowerShell in the project directory and create a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell prevents environment activation, you can still install packages using the virtual environment's Python executable:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Configure the API key

Create a local `.env` file beside the notebook with:

```text
GROQ_API_KEY=gsk_your_key_here
```

Replace the placeholder with your own key. Never paste the real key into the notebook, README, screenshots, source control, or assignment submission. The notebook checks that `GROQ_API_KEY` is available and has the expected `gsk_` prefix.

## Run the notebook

1. Open the project folder in VS Code.
2. Open `medicare_followup_agent.ipynb`.
3. Select the Python interpreter and Jupyter kernel from the virtual environment.
4. Restart the kernel.
5. Choose **Run All** and wait for the LLM-backed cells to finish.
6. Confirm that outputs are visible and the final missed-appointment validation reports `PASS`.

The LLM calls can take time and require a working API key. Running the notebook sends prompt content and tool-returned patient data to the configured API provider. Only use data and services you are authorized to use.

## Notebook workflow

### 1. Load and explore data

The notebook loads the CSV into a pandas DataFrame, displays sample rows, summarizes demographic/vital/visit-gap data, counts diagnoses and missed appointments, examines clinical-note frequencies, and plots missed appointments and visit gaps. It also checks for missing values and inconsistent blood-pressure readings.

### 2. Define agent tools

The notebook exposes three functions to the LLM:

- `get_patient_record(patient_id)` — returns one patient's record.
- `get_missed_appointment_patients(min_days_since_visit=0)` — returns patients marked as having missed their last appointment, optionally filtered by visit gap.
- `filter_patients_by_risk_signals(max_spo2=100, min_bp_sys=0, min_days_since_visit=0)` — filters records using the supplied vital-sign and visit-gap bounds.

These are data-retrieval/filtering tools. The LLM decides whether and how to call them during the agent loop.

### 3. Run the agent loop

`run_followup_agent` sends the system prompt and user request to the configured Groq model. The model may request tool calls; the notebook executes those calls against the local DataFrame and returns the results to the model. The loop allows up to six tool-calling steps.

### 4. Analyze one patient

The notebook selects a patient marked as having missed an appointment, retrieves that record through the tool interface, and asks the LLM to separate recorded facts from cautious inferences and provide non-clinical coordination suggestions.

### 5. Follow up missed appointments

The LLM produces a table covering the missed-appointment cohort. A Python validation cell checks that each expected patient appears once and has a recognized priority. It calculates priority totals from the table rather than relying on counts written by the model.

## Dataset

The supplied CSV contains 100 records and these 18 input columns:

| Category | Columns |
|---|---|
| Patient | `patient_id`, `patient_name`, `age`, `gender` |
| Clinical history | `diagnosis`, `current_medication`, `notes` |
| Laboratory result | `lab_test`, `lab_value`, `lab_unit` |
| Visits | `last_visit_date`, `next_scheduled_visit`, `days_since_last_visit`, `missed_last_appointment` |
| Vitals | `vitals_bp_systolic`, `vitals_bp_diastolic`, `vitals_heart_rate`, `vitals_spo2` |

The notebook adds a derived `bp_reading_valid` column to flag systolic readings that are not greater than diastolic readings. In the currently supplied dataset, the notebook reports 15 missed appointments and one inconsistent blood-pressure reading; these counts will change if the CSV changes.

## Validation and expected behavior

The notebook's final validation checks patient coverage, duplicate or unexpected IDs, missing IDs, and missing/invalid priority labels. Priority totals are calculated from the report table on each run, so they may vary with the LLM's classifications.

The current notebook is within the assignment's 250-line executable-code limit. Always run the current saved version from a restarted kernel before submission; saved outputs from an earlier version may not correspond to the latest code or prompts.

## Safety, privacy, and limitations

- This is a prototype for education and demonstration only. It is not intended for real-world diagnosis, triage, prescribing, or autonomous care.
- LLM-generated risk assessments and priorities may be incomplete, inconsistent, or incorrect. A licensed clinician must review all patient-specific conclusions and any care decisions.
- The prompts instruct the model not to diagnose, recommend medication changes, order tests, or invent deadlines. Prompt instructions are not a guarantee; review each generated output.
- Dates in the dataset are historical. Do not interpret generated dates as current appointments without verification.
- Patient names, diagnoses, medications, labs, notes, and vital signs can be sensitive health information. Do not send real or identifiable patient data to an external API unless your organization has explicitly authorized that use. Use approved, de-identified or synthetic data for demonstrations where appropriate.
- Keep `.env` and API keys private. Submit only the files requested by your instructor; do not include credentials.

## Troubleshooting

| Problem | Check |
|---|---|
| `patient_data.csv` not found | Ensure it is beside the notebook and the notebook's working directory is the project folder. |
| Missing/invalid `GROQ_API_KEY` | Check the local `.env` file or environment variable. Do not expose the key in notebook output. |
| API/authentication or rate-limit error | Verify the key, account access, network connectivity, and provider limits. |
| Missed-patient validation fails | Review the report table for missing, repeated, unexpected, or unprioritized patient rows. |
| Output differs between runs | LLM responses can vary. Review the current output against the CSV and safety requirements. |

