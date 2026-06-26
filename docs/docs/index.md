# EO_DISTANCE_WATER_SEAPORT

Module for computing water quality indices along the coastal strip of the Gulf of Gdańsk using Sentinel-2 L2A imagery. It generates monthly rasters for two indices:

- **CDOM** (Coloured Dissolved Organic Matter) – dissolved organic matter in water; computed as `(B3 − B2) / (B3 + B2)`
- **NDCI** (Normalised Difference Chlorophyll Index) – chlorophyll content; computed as `(B5 − B4) / (B5 + B4)`

It then extracts index values at 20 control points (P1–P20) along the coastline, from Gdynia to the Vistula river mouth.

---

## Source files

| File | Role |
|---|---|
| `config_cdom.py` | CDOM parameters (AOI, year, month, paths, thresholds) |
| `config_ndci.py` | NDCI parameters (same structure) |
| `run_water_component.py` | Main runner – computes indices and triggers point extraction |
| `run_cdom_year.py` | Year and month range config for CDOM (edit manually) |
| `run_ndci_year.py` | Year and month range config for NDCI (edit manually) |
| `extract_cdom_points_from_month_rasters.py` | Extracts CDOM values at control points + generates plots |
| `extract_ndci_points_from_month_rasters.py` | Extracts NDCI values at control points + generates plots |

---

## How to run

### Option 1 – CLI arguments (recommended)

```bash
cd EO_DISTANCE_WATER_SEAPORT
python run_water_component.py --year 2024 --start-month 1 --end-month 12
```

Add `--force` to overwrite existing output files.

### Option 2 – JSON context file

```bash
python run_water_component.py --context /path/to/context.json
```

`context.json` format:
```json
{
  "year": 2024,
  "months": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
  "paths": {
    "water_preprocessed": "../EO_ENVIRONMENTAL_PREPROCESSING/preprocessed/water"
  }
}
```

### Option 3 – point extraction only (after rasters already exist)

Edit `run_cdom_year.py` / `run_ndci_year.py` (set `YEAR` and `MONTHS`), then run:

```bash
python extract_cdom_points_from_month_rasters.py
python extract_ndci_points_from_month_rasters.py
```

---

## Input data

The script reads monthly band rasters (`b02_mean`, `b03_mean`, `b04_mean`, `b05_mean`) produced by the `EO_ENVIRONMENTAL_PREPROCESSING` module. Default path:

```
../EO_ENVIRONMENTAL_PREPROCESSING/preprocessed/water/<year>_<MM>/
```

Water mask (used to filter out land pixels):
```
../EO_ENVIRONMENTAL_PREPROCESSING/assets/maska_wody/warstwa_wody_terra_checked.tif
```

---

## Output structure

```
outputs/
├── cdom_month_out/
│   ├── <year>_<MM>/
│   │   ├── cdom_mean_<year>_<MM>.tif          # float32 raster
│   │   ├── cdom_mean_<year>_<MM>_rgb.tif      # RGB visualisation
│   │   ├── cdom_points_<year>_<MM>.csv        # values at 20 control points
│   │   ├── monthly_stats.csv                  # min/max/mean for the month
│   │   └── inventory.csv                      # list of Sentinel scenes used for compositing
│   ├── cdom_points_<year>_all_months.csv      # all points, full year
│   ├── extract_points_summary_<year>.csv      # extraction status log
│   └── plots_points_<year>/
│       └── cdom_points_P1_P20_<year>_<MM>.png # value profile plot along the coastline
│
└── ndci_month_out/
    └── (same structure as cdom_month_out)
```

---

## Control points (P1–P20)

20 points distributed along the Gulf of Gdańsk from P1 (open sea, N of Gdynia) to P20 (Vistula mouth). Each point is buffered by 100 m (default) and statistics are extracted from the buffer area (mean, min, max, valid pixel count).

Key locations:
- P2–P3 – Port of Gdynia
- P6–P7 – Sopot
- P9 – Gdańsk Harbour Canal
- P10 – Westerplatte
- P11–P13 – Port of Gdańsk
- P15, P20 – Vistula river mouths (Śmiała, main outlet)

---

## Dependencies

Requires `EO_ENVIRONMENTAL_PREPROCESSING` to have been run first — the `preprocessed/water/` folder with per-month band rasters must exist.
