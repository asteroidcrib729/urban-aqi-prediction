# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `.editorconfig`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `CHANGELOG.md`, `.github/CODEOWNERS`, PR template, and GitHub issue forms.
- Automated **Dependabot** (`pip` and `github-actions`), **CodeQL**,
  **Dependency Review**, **Security Audit** (`pip-audit`, **Bandit**,
  **Gitleaks**), and **GitHub Pages** deployment workflows.
- Embedded visual charts, model benchmark summary table, CI/Security/Pages
  badges, and live interactive map link in `README.md`.

### Changed

- Updated Python dependency minimum bounds in `pyproject.toml` and
  `requirements.txt` to latest stable releases (`ipykernel 7.4.0`,
  `ipython 9.19.1`, `jupyter_client 8.10.0`, `pandas 3.1.2`,
  `pandas-stubs 3.1.2.261202`, `scikit-learn 1.10.0`,
  `types-seaborn 0.13.2.20261217`).
- Upgraded GitHub Actions workflow actions to Node 24-compatible latest majors.
- Condensed IDE/Pyrefly setup documentation into `CONTRIBUTING.md` and a
  collapsible section in `README.md`.

## [0.1.0] - 2026-11-25

### Added

- 30-city Pakistan daily air quality + ERA5 weather dataset
  (`dataset/pakistan_air_quality_daily.csv`, `47,190` rows x `29` columns,
  `2022-08-05` to `2026-11-24`).
- Dual forecasting pipeline inside `urban-aqi-prediction.ipynb`:
  next-day `PM2.5` regression (`LinearRegression`) and smog episode risk
  classification (`StandardScaler` + balanced `LogisticRegression`).
- Integrated Open-Meteo acquisition, validation, retry/backoff, and atomic CSV
  persistence directly in Section 1 (no standalone scripts).
- Exported visualizations (`eda_overview.png`, `lahore_pacf.png`,
  `model_evaluation.png`, `winter_smog_city_ranking.png`,
  `city_dashboard_overview.png`, `pakistan_air_quality_map.html`).
- Automated `unittest` validation suite (`tests/test_project.py`), Pyrefly and
  Ruff workspace configs, MIT license, and GitHub Actions CI.
