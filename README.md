# Halden Credit: Complaint Desk Triage

This project builds and compares two routers for assigning free-text complaints to one of eight Halden Credit desks:

- Credit reporting
- Debt collection
- Cards
- Bank and transfers
- Mortgage
- Student loan
- Vehicle loan
- Other lending

The project uses the frozen data pack in [`halden_data_pack/`](./halden_data_pack/). The source material and assessment requirements are in the PDF files at the repository root.

## Project status

Phase 1 is complete: the repository foundation, dependency specification, and output directories are in place. Model training and evaluation will be added in later phases.

## Environment setup

Python 3.11 or newer is recommended.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The supplied virtual environment is intentionally ignored by Git. Do not commit API keys or provider credentials.

## Data files

| File | Purpose |
| --- | --- |
| `halden_data_pack/halden_sample.csv` | 20,000 labelled complaints for training and held-out evaluation |
| `halden_data_pack/eval_pool.csv` | 480 complaints used to create each learner's eval-40 |
| `halden_data_pack/drift_window.csv` | 2,000 later complaints for drift analysis |
| `halden_data_pack/make_eval40.py` | Deterministically creates five complaints per desk |
| `halden_data_pack/build_sample.py` | Rebuilds the frozen sample from an archive export |
| `halden_data_pack/make_drift.py` | Rebuilds the drift window from an archive export |

## Planned execution phases

1. Audit the data and establish a majority-desk baseline.
2. Train and track the TF-IDF plus Logistic Regression router.
3. Run the LLM router on a learner-specific eval-40.
4. Compare accuracy, macro-F1, and misroutes per 1,000 complaints.
5. Add tuning, error analysis, JSON reply validation, attacks, guardrails, and drift analysis.

## Reproducibility

Use fixed random seeds for splits and experiments. Keep prompts, raw LLM responses, parsed predictions, MLflow runs, and gate evidence under version control when they are created.

