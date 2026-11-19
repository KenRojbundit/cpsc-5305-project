# CPSC 5305 Project — Predicting Asthma Control Using Patient Data

Niyah Thurman, Supavit Rojbundit, Gayathri Mounika Vankayalapati

Course project using clinical data from the Division of Allergy Respiratory
Medicine at Soonchunhyang University Bucheon Hospital (ESCORT study): 100
asthmatic patients with daily PEFR logs, plus metadata for 114 patients. The
progress report is written in the team's Google Doc and is not tracked here.

## Setup

The pipeline reads `scratch/2024-Data/` — `PEFR_asthma_114_medinfo_07.15.xlsx` and
the `SCH_asthma_114/` diary workbooks. This is patient data, so it is not
committed here; place your own copy there. The metadata workbook is
password-protected. The notebook opens it in memory using the study's
workbook password.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name cp5305 --display-name "Python 3 (CPSC 5305)"
```

Run all cells of `notebooks/01_data_cleaning.ipynb` with the "Python 3
(CPSC 5305)" kernel, or at the repo root:

```bash
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.kernel_name=cp5305 \
  --ExecutePreprocessor.timeout=900 notebooks/01_data_cleaning.ipynb
```

Run the notebook from the repo root. It writes the cleaned CSVs to
`scratch/processed/` and reads them back for the analysis. Use `scratch/`
for private data, local plans, and review files.
