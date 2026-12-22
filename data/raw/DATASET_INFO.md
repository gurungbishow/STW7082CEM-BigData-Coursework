# Raw Dataset Information

The exact raw snapshot (`complete_series.csv`, `34,000,969` bytes / `32.43 MiB`, `221,263 × 38`) used in all experiments is **included directly in this folder** (`data/raw/complete_series.csv`) so the pipeline can be reproduced byte-for-byte.

- **Dataset:** World Bank Poverty and Inequality Platform (PIP) Complete Series (`v2026-09-22`), redistributed by Our World in Data
- **Exact Snapshot Dimensions:** `221,263` rows × `38` columns
- **Exact File Size:** `34,000,969` bytes (`32.43 MiB`)
- **SHA-256:** `99828cca5a647340c9e45e8b846109752d79cd9a7af400a710dcaefc9e2917ae`

### Source URLs

- **Original download URL (archived 17 Dec 2026, now HTTP 404):** https://catalog.ourworldindata.org/wb/world_bank_pip/complete_series.csv
- **Current live OWID Garden Parquet mirror (verified 22 Dec 2026, `227,325 × 38` — same 38 columns, `+6,062` rows from the new `$8.30–$30/day` / `$6.85–$30/day` band):** https://catalog.ourworldindata.org/garden/wb/2026-09-22/world_bank_pip/complete_series.parquet
- **OWID Metadata JSON:** https://catalog.ourworldindata.org/garden/wb/2026-09-22/world_bank_pip/complete_series.meta.json
- **Upstream World Bank Sources:**
  - https://pip.worldbank.org/
  - https://datacatalog.worldbank.org/search/dataset/0063646/_poverty_and_inequality_platform_pip_percentiles

### Verify Checksum on Windows (PowerShell)

```powershell
Get-FileHash -Path "data\raw\complete_series.csv" -Algorithm SHA256
```

Processed Parquet outputs (`data/processed/`), exported Tableau CSVs (`tableau_exports/`), and fitted Spark MLlib models (`models/`) are also included.
