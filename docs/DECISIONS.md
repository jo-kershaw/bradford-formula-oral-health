# Analysis decisions

Analysis parameters are defined in `scripts/analysis_settings.py`.

## Study definitions

- **Study population:** selected by birth dates and available follow-up.
- **Exposure:** specialist-formula prescriptions identified using the medication-name lookup. The primary analysis requires at least one qualifying prescription before age 12 months; two or more distinct prescription dates are used for sensitivity analysis.
- **Outcome:** at least one dental general anaesthetic (GA) within the selected age window. Each child is counted once per window.
- **Adjustment:** ethnicity, deprivation and birth year. Variables are configurable.
- **Coverage:** checks ensure the selected age windows are supported by the available records.

## Data and outputs

- **Data:** real records are analysed within Bradford; synthetic data are used for demonstrations and testing.
- **Denominators:** population comparisons use the full eligible study population.
- **Results:** each run creates a separate timestamped folder. Analysis plots follow the selected settings; data-overview plots describe the source data.
- **External reference:** published OHID data are kept separate from Bradford results.

## Repository

GitHub contains reusable code, tests and approved reference data. Secure records and generated results are excluded.

