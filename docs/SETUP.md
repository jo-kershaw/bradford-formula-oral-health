
# Getting started

Run these commands from the repository folder using a suitable Python environment.

## Install dependencies

```bash
python -m pip install -r requirements-dev.txt
```

## Run the tests

Run all automated tests:

```bash
python -m pytest -q
```

The tests check the analysis calculations, SQL construction, adjusted model and output organisation using synthetic or reference data. **Bradford database access is not required.**

All tests should pass. If a test fails, pytest displays the failure details.

## Synthetic demonstration

```bash
python scripts/run_synthetic.py
```

This generates example tables and figures using fabricated data, without connecting to Bradford.

## Bradford analysis

Within the Bradford secure environment, install dependencies from `requirements-secure.txt` if needed, and review the study definitions in `scripts/analysis_settings.py`.

Run:

```bash
python scripts/run_analysis.py
```

Bradford's database connection configuration must be available in that environment. To use a different database schema, adapt the source-data queries in `scripts/sql_backend.py`.

## Finding results

Each run creates `results/secure/<timestamp>/` or `results/synthetic/<timestamp>/`.

- `plots/` — generated figures.
- `tables/` — tables grouped by analysis type, with separate `csv/` and `markdown/` folders.
- `RUN_INFO.txt` — settings used for the run.
