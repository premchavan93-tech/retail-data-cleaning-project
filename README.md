# Retail Store Sales — Data Cleaning Project

**Summary**
This repository contains a complete, portfolio-ready data cleaning project for a Retail Store Sales dataset. It includes the raw dataset, a reproducible Jupyter notebook with step-by-step cleaning, a QA-style defect log, EDA figures, and a cleaned output dataset ready for analysis.

**What's included**
- `data/` — raw and cleaned CSV files
- `notebooks/` — Jupyter notebooks used for cleaning and analysis
- `reports/` — defect log and EDA figures
- `src/` — helper scripts (if any)
- `docs/` — additional documentation

**How I cleaned the data**
See `notebooks/Clean_DataSet.ipynb` and `notebooks/data_quality_assessment.ipynb` for the full workflow:
- Loaded data and explored structure and missingness
- Removed duplicates and trimmed whitespace
- Standardized categorical values and parsed dates
- Converted numeric-like strings to numeric types
- Imputed missing numeric values conservatively (median)
- Recomputed `Total Spent` where necessary (Price × Quantity)
- Flagged outliers (IQR) for manual review
- Saved a cleaned CSV for downstream analysis

**How to run**
1. Clone the repo:
```
git clone <repo-url>
cd retail-data-cleaning-repo
```
2. Install dependencies:
```
pip install -r requirements.txt
```
3. Open and run the notebook:
```
jupyter notebook notebooks/Clean_DataSet.ipynb
```

**Files to review**
- `data/retail_store_sales.csv` — raw data (if included)
- `data/cleaned_retail_store_sales.csv` — cleaned output
- `notebooks/Clean_DataSet.ipynb` — main notebook
- `reports/defect_log.xlsx` — QA-style defect log
- `reports/figures/` — PNG figures from EDA

**License**
MIT License — see `LICENSE`

**Contact**
Your Name — your.email@example.com
LinkedIn: https://www.linkedin.com/in/yourprofile
