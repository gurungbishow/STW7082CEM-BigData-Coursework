# Big Data Analytics and Machine Learning for Poverty Prediction and Socioeconomic Inequality Analysis Across Developing Countries

**Module:** STW7082CEM — Big Data Management and Data Visualisation (September Intake 2026 – Regular)  
**Student:** Bishow Gurung (ID: 17624457)  
**Programme:** MSc Data Science and Computational Intelligence (Softwarica College of IT & E-Commerce / Coventry University)  
**Authoring Host:** `BG-LENOVO` (Windows 11, 20 logical CPUs, 15.73 GB RAM)

> **Purpose:** Supporting code, processed outputs, fitted Spark MLlib models, Tableau Public workbook, and local execution evidence for the STW7082CEM coursework submission. Confidential module briefs and draft documents are intentionally excluded.

## Verified Local Environment (`BG-LENOVO`)

| Component | Version / Configuration |
| :--- | :--- |
| Operating System | Windows 11 (`20` logical CPUs, `15.73 GB` RAM) |
| Python | `3.15.2` |
| Java | Oracle Java `25.0.5.1` (`JAVA_HOME=C:\Java`) |
| Apache Spark / PySpark | `4.3.0` (`SPARK_HOME=C:\Spark`, `local[*]`) |
| Hadoop Windows Utilities | `C:\Hadoop` (`winutils.exe`, `hadoop.dll`) |
| Primary Visualisation Tool | Tableau Public `2026.3` |
| Supplementary Diagnostic Library | Matplotlib `3.11.2`, NumPy `2.5.5` |

## Repository Structure

```text
├── src/                      # 6 executed PySpark Jupyter notebooks (.ipynb)
│   ├── 01_spark_initialisation.ipynb
│   ├── 02_data_ingestion_and_quality.ipynb
│   ├── 03_data_cleaning_and_features.ipynb
│   ├── 04_eda_and_tableau_exports.ipynb
│   ├── 05_regression_modelling_and_evaluation.ipynb
│   └── 06_supplementary_ml_diagnostics.ipynb
├── data/
│   ├── raw/                  # complete_series.csv (221,263 x 38, 32.43 MiB) + DATASET_INFO.md
│   └── processed/            # Unstacked Parquet outputs & feature_config.json (31 files)
├── models/                   # 8 fitted Spark MLlib PipelineModels + benchmark_results.json
├── tableau_exports/          # 8 PySpark-exported CSVs + STW7082CEM_Poverty_Inequality.twbx
├── screenshots/              # 42 local execution & Tableau PNG captures + 9 ML diagnostic plots (ml_plots/)
├── requirements.txt          # Python package versions
└── .gitignore
```

## Dataset Provenance

- **Source:** World Bank Poverty and Inequality Platform (PIP) Complete Series (`v2026-09-22`), redistributed by Our World in Data
- **Original CSV URL (archived 17 Dec 2026, now HTTP 404):** https://catalog.ourworldindata.org/wb/world_bank_pip/complete_series.csv
- **Live OWID Parquet Mirror (`227,325 × 38`, `+6,062` rows from new `$8.30–$30/day` band):** https://catalog.ourworldindata.org/garden/wb/2026-09-22/world_bank_pip/complete_series.parquet
- **Raw Dimensions:** `221,263` rows × `38` columns (`34,000,969` bytes / `32.43 MiB`)
- **SHA-256:** `99828cca5a647340c9e45e8b846109752d79cd9a7af400a710dcaefc9e2917ae`
- **Analytical Dataset:** `2,587` country-year-welfare surveys (`183` entities, `172` country groups), retaining `32` of `38` original attributes (`84.21%`)

The exact `221,263 × 38` raw CSV snapshot is included in [`data/raw/complete_series.csv`](data/raw/complete_series.csv) for full reproducibility (push with Git or GitHub Desktop, as it exceeds GitHub's 25 MB web-upload cap). See [`data/raw/DATASET_INFO.md`](data/raw/DATASET_INFO.md) for checksum verification and upstream source links.

## Held-Out Regression Benchmark (`n = 517` Unseen Test Surveys, 35 Country Groups)

Country-grouped split (`seed = 7082`): `2,070` training surveys (`80.02%`, `137` groups) vs. `517` held-out test surveys (`19.98%`, `35` unseen groups), 3-fold cross-validation (`models/benchmark_results.json`).

| Config | Model | Features | Train Time (s) | Test RMSE (pp) | Test MAE (pp) | Test R² |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Config A (Inequality Only) | Linear Regression (ElasticNet) | 29 | 44.29 | 13.6963 | 8.3553 | 0.3007 |
| Config A (Inequality Only) | Decision Tree | 29 | 31.41 | 13.3334 | 7.8142 | 0.3372 |
| Config A (Inequality Only) | Random Forest | 29 | 87.90 | 12.8755 | 6.7989 | 0.3820 |
| Config A (Inequality Only) | Gradient-Boosted Trees | 29 | 223.18 | 13.0020 | 6.8293 | 0.3698 |
| Config B (Inequality + Welfare) | Linear Regression (ElasticNet) | 38 | 28.11 | 5.4053 | 4.1255 | 0.8911 |
| Config B (Inequality + Welfare) | Decision Tree | 38 | 28.97 | 2.0638 | 0.9268 | 0.9841 |
| **Config B (Inequality + Welfare)** | **Random Forest (Best)** | **38** | **81.09** | **1.6329** | **0.6715** | **0.9901** |
| Config B (Inequality + Welfare) | Gradient-Boosted Trees | 38 | 243.34 | 1.8724 | 0.9099 | 0.9869 |

## Reproducing the Pipeline

1. **Verify raw CSV** at `data/raw/complete_series.csv` (already included; see `data/raw/DATASET_INFO.md` for SHA-256 checksum).
2. **Install Python dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```
   Ensure `JAVA_HOME`, `SPARK_HOME` (Apache Spark `4.3.0`), and `HADOOP_HOME` (Windows `winutils.exe` / `hadoop.dll`) are configured.
3. **Run notebooks in order** from the repository root:
   ```powershell
   jupyter notebook
   ```
   Execute `src/01_spark_initialisation.ipynb` through `src/06_supplementary_ml_diagnostics.ipynb` sequentially. While a `SparkSession` is active, inspect jobs at `http://localhost:4040`.
4. **Open Tableau Public workbook:** Open `tableau_exports/STW7082CEM_Poverty_Inequality.twbx` in **Tableau Public 2026.3** (contains 17 worksheets across 3 dashboards).
