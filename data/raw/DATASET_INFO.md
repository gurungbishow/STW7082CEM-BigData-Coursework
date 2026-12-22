# Raw Dataset Information

The raw CSV (`complete_series.csv`) is `34,000,969` bytes (`32.43 MiB`), which exceeds GitHub's 25 MB browser-upload limit, so it is not stored directly in this folder. Download it using the direct link below and place it at `data/raw/complete_series.csv` before re-running notebooks `01`–`06`.

- **Dataset:** World Bank Poverty and Inequality Platform (PIP) Complete Series (`v2026-09-22`), redistributed by Our World in Data
- **Direct Download URL:** https://catalog.ourworldindata.org/wb/world_bank_pip/complete_series.csv
- **Expected File Size:** `34,000,969` bytes (`32.43 MiB`)
- **Expected Dimensions:** `221,263` rows × `38` columns
- **Expected SHA-256:** `99828cca5a647340c9e45e8b846109752d79cd9a7af400a710dcaefc9e2917ae`

### Verify Checksum on Windows (PowerShell)

```powershell
Get-FileHash -Path "data\raw\complete_series.csv" -Algorithm SHA256
```

Processed Parquet outputs (`data/processed/`), exported Tableau CSVs (`tableau_exports/`), and fitted Spark MLlib models (`models/`) are already included in this repository so results can be inspected without re-downloading the raw file.
