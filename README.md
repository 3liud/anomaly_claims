# Anomaly Detection in Medical Claims (Local)

Detect likely-fraud / mispricing anomalies using Isolation Forest (with an optional Autoencoder), stack:
- **dbt + DuckDB** for feature engineering
- **scikit-learn** Isolation Forest
- **Dash** for inspection

## Data
Place CSV at `data/MedicalClaimsSynthetic1M.csv` (as you already did). If your columns differ, update `models/staging_claims.sql`.

Dataset reference: *MedicalClaimsSynthetic1M* on Kaggle.
download dataset here: https://www.kaggle.com/datasets/drscarlat/medicalclaimssynthetic1m
## Setup (Mac)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
