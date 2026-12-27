# Pakistan Air Quality & Winter Smog Forecasting

[![CI](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/codeql.yml)
[![Security](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/security.yml)
[![Pages](https://github.com/asteroidcrib729/urban-aqi-prediction/actions/workflows/pages.yml/badge.svg)](https://asteroidcrib729.github.io/urban-aqi-prediction/)
[![Python 3.14.7](https://img.shields.io/badge/python-3.14.7-blue.svg)](.python-version)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

End-to-end **PM2.5** and **Winter Smog Episode** forecasting (`t+1`) across
**30 major Pakistani cities** combining Copernicus CAMS air quality data with
ECMWF ERA5 historical weather, packaged in a single validated Jupyter notebook
with an interactive Folium map.

**[Live Interactive 30-City Map (GitHub Pages)](https://asteroidcrib729.github.io/urban-aqi-prediction/)**

## Model Benchmarks

Evaluated on a leak-free chronological per-city split (`80%` Train: `37,560` |
`10%` Validation: `4,710` | `10%` Test: `4,710`) using `88` engineered
pollutant and meteorological features:

| Split      | All-Season RMSE | All-Season MAE | All-Season R² | Winter RMSE (`Nov–Feb`) | Winter MAE | Smog ROC-AUC (`≥55.5 µg/m³`) | Smog PR-AUC |
| :--------- | --------------: | -------------: | ------------: | ----------------------: | ---------: | ---------------------------: | ----------: |
| Validation | `14.24`         | `9.10`         | `0.8076`      | `20.38`                 | `13.55`    | `0.9487`                     | `0.8461`    |
| Test       | `13.35`         | `8.82`         | `0.7723`      | `22.05`                 | `15.01`    | `0.9372`                     | `0.8598`    |

- **PM2.5 Regressor:** `LinearRegression` (non-negative clipped predictions)
- **Smog Classifier:** `Pipeline(StandardScaler, LogisticRegression(class_weight='balanced'))`
- **Winter Seasonality:** `Nov–Feb` averages **`68.18 µg/m³`** PM2.5 (`15,150`
  city-days) vs. **`36.37 µg/m³`** in `Mar–Oct` (`32,040` city-days);
  `12,287` total smog days (`26.0%`).

## Visualizations

### Model Evaluation & Smog ROC Curve

![Model Evaluation and Smog Classifier ROC](visualizations/model_evaluation.png)

### Winter Smog City Ranking & Per-City Holdout Error (30 Cities)

![Winter Smog City Ranking and Test RMSE](visualizations/winter_smog_city_ranking.png)

### Interactive City Dashboard Overview (Default: Lahore)

![Lahore 30-Day Forecast and Top Correlations](visualizations/city_dashboard_overview.png)

> Explore the live 30-city Folium map (`Esri.WorldTopoMap`) directly on
> [GitHub Pages](https://asteroidcrib729.github.io/urban-aqi-prediction/) or
> open `visualizations/pakistan_air_quality_map.html` locally.

<details>
<summary><strong>Exploratory Data Analysis & PACF Charts</strong></summary>

![EDA Overview: Pollutant/Weather Correlations, AQI Categories, and Top 12 Cities](visualizations/eda_overview.png)

![Partial Autocorrelation for Lahore PM2.5 and PM10](visualizations/lahore_pacf.png)

</details>

## Methodology & Data Pipeline

- **Dataset (`dataset/pakistan_air_quality_daily.csv`):** `47,190` rows × `29`
  columns (`2022-08-05` to `2026-11-24`, `30` cities across Punjab, Sindh,
  Khyber Pakhtunkhwa, Balochistan, ICT, Azad Kashmir, and Gilgit-Baltistan;
  `0` missing values). Sourced from Open-Meteo
  [CAMS Air Quality](https://open-meteo.com/en/docs/air-quality-api) and
  [ERA5 Historical Weather](https://open-meteo.com/en/docs/historical-weather-api).
- **Integrated Acquisition & Edge-Case Validation:** Section 1 of
  `urban-aqi-prediction.ipynb` handles batched Open-Meteo fetching (when the
  CSV is missing, corrupt, or `REFRESH_DATASET = True`), HTTP `429`/`5xx`
  retry/backoff, schema/date/null/bound validation (`DatasetValidationError`),
  atomic CSV persistence, and offline cache fallback — no standalone scripts.
- **Leak-Free Feature Engineering (`88` features):** Strictly `city_id`-grouped
  lag (`1, 2, 3` days) and rolling (`3, 7` days) features across CAMS
  pollutants/AOD and ERA5 weather (`temp_mean`, `temp_min`, `temp_range`,
  `dew_point_spread`, `humidity_mean`, `wind_speed_mean`, `pressure_mean`,
  `precip_sum`, `cloud_cover_mean`), excluding target-derived AQI labels.

## Quickstart

```bash
python --version   # Targets global Python 3.14.7
pip install -r requirements.txt
pyrefly check
python -m unittest discover -s tests -v
jupyter notebook urban-aqi-prediction.ipynb
```

<details>
<summary><strong>Project Structure, IDE Configuration & Troubleshooting</strong></summary>

- `urban-aqi-prediction.ipynb` — End-to-end acquisition, EDA, modeling, and
  `ipywidgets` + `folium` dashboard.
- `dataset/pakistan_air_quality_daily.csv` — Daily 30-city CAMS + ERA5 dataset.
- `model/pakistan_aqi_smog_models.pkl` — Serialized `pm25_model`,
  `smog_classifier`, `feature_columns`, `city_map`, and `smog_threshold_ugm3`.
- `visualizations/` — Exported PNG charts and interactive HTML map.
- `tests/test_project.py` — Automated `unittest` validation suite.
- `.github/` — CI, CodeQL, Dependency Review, Security Audit (`pip-audit`,
  Bandit, Gitleaks), GitHub Pages deployment, Dependabot, CODEOWNERS, PR
  template, and issue forms.
- `.editorconfig`, `.python-version`, `pyproject.toml`, `requirements.txt`,
  `pyrefly.toml`, `.vscode/` — Workspace formatting, Python `3.14.7`, Ruff,
  and Pyrefly setup.

See [CONTRIBUTING.md](CONTRIBUTING.md) for full VS Code, Pyrefly, Jupyter
kernel, and troubleshooting instructions.

</details>

## Security & Governance

- Report vulnerabilities privately per [SECURITY.md](SECURITY.md).
- Community expectations are documented in
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Release history is tracked in [CHANGELOG.md](CHANGELOG.md).

## License

Licensed under the [MIT License](LICENSE).
