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
# Analysis decisions

This records the main choices in the current analysis. The study population, exposure and outcome settings are defined in `scripts/analysis_settings.py`.

## Study definitions

- **Exposure:** qualifying specialist-formula prescriptions are identified using the project medication-name lookup. Prescribing occasions can be counted as distinct child–date combinations; the minimum number and age window are configurable.
- **Outcome:** dental general anaesthetic (GA) is assessed within configurable child-age windows. Child-level outcomes count each child once, separately from counts of GA records.
- **Analysis:** the study population, follow-up requirements and adjustment variables (including ethnicity, deprivation and birth year) are specified through the settings file. The 2+ prescribing-date definition has also been tested as a sensitivity analysis.

## Data and reporting

- **Two execution modes:** `run_analysis.py` uses the secure Bradford environment; `run_synthetic.py` generates fabricated examples for demonstrations and automated tests.
- **Separate outputs:** each run has a timestamped results folder. `analysis` figures follow the selected settings; `data_overview` figures describe the source extracts, including some explicitly fixed historical definitions.
- **Population comparisons:** the specialist-formula extract is part of the Bradford population, so ethnicity and IMD proportions use the population denominator without adding the formula group twice. The two groups are classified consistently.
- **External reference:** published OHID statistics and their citation are stored separately from Bradford analysis data.

## Repository

The repository contains reusable code, tests and reference material. Generated data and results remain outside version control. The repository is currently private; future ownership, licensing and wider release can be agreed separately.
