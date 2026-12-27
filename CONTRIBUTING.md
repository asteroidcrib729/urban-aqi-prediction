# Contributing Guide

Thank you for your interest in contributing to **Pakistan Air Quality & Winter
Smog Forecasting** (`urban-aqi-prediction`).

## Local Development Setup

This repository targets the global Python `3.14.7` interpreter (no project-local
`.venv` is required).

1. Verify Python `3.14.7` is installed:

   ```bash
   python --version
   ```

2. Install runtime and typing dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the repository in VS Code. The shared workspace configuration in
   `.vscode/settings.json` and `.vscode/extensions.json` sets up:
   - `ms-python.python` + `ms-python.vscode-python-envs` (`system` + `pip`).
   - `meta.pyrefly` (`python.languageServer: "None"`,
     `pyrefly.pyreflyExecutable: "bundled"`,
     `python.pyrefly.diagnosticMode: "workspace"`,
     `python.pyrefly.syncNotebooks: true`).
   - `charliermarsh.ruff` (`E4`, `E7`, `E9`, `F`, `I`).
   - `ms-toolsai.jupyter` (`jupyter.excludeUserSitePackages: false`).
   - `davidanson.vscode-markdownlint`.

   > Adjust `python-interpreter-path` and `site-package-path` in `pyrefly.toml`
   > (and `python.defaultInterpreterPath` in `.vscode/settings.json`) if your
   > local Python `3.14` installation resides at a different path.

## Making Changes

1. Create a feature or fix branch from `main`.
2. Keep all pipeline logic inside `urban-aqi-prediction.ipynb` (no standalone
   runtime scripts).
3. If you modify data loading or modeling cells, re-execute all notebook cells
   from scratch and ensure `0` errors and `0` warnings.
4. Keep exported charts in `visualizations/` and serialized models in `model/`
   synchronized with notebook outputs.

## Pre-Commit Verification Checklist

Run these checks before opening a pull request:

```bash
ruff check .
pyrefly check
python -m unittest discover -s tests -v
pip-audit -r requirements.txt
```

For Markdown files (`README.md`, `CONTRIBUTING.md`, `SECURITY.md`, etc.),
verify clean linting with Markdownlint (`npx --yes markdownlint-cli *.md`).

## Troubleshooting

- **Missing packages in Jupyter kernel:** Confirm VS Code selects the Python
  `3.14.7` interpreter configured in `.vscode/settings.json` and that
  `jupyter.excludeUserSitePackages` remains `false`.
- **Map tiles failing locally:** `visualizations/pakistan_air_quality_map.html`
  uses `Esri.WorldTopoMap` instead of OpenStreetMap/CARTO so tiles render over
  `file://` without `Referer` blocks or API-key watermarks.
- **Pyrefly cannot resolve packages:** Pass `--python-interpreter-path` and
  `--site-packages-path` to `pyrefly check` (matching
  `.github/workflows/ci.yml`).
