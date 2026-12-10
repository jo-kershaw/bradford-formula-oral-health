# Infant formula prescription search lists

Medication-name lists used to identify formula prescriptions in the Connected Bradford study of specialist infant formula prescribing and childhood dental general anaesthesia.

## Files

- **`prescription_extraction_names_full.csv`** — 122 medication names used for the original prescription extraction.
- **`prescription_extraction_names_cmpa.csv`** — 94 names retained for the analysis restricted to formulas used in managing cow's milk allergy (CMPA).

The lists preserve the original medication descriptions, including historical product names, manufacturer variants and spelling errors. The CMPA list excludes anti-reflux, comfort, lactose-free, standard first-milk and Infatrini products.

## Method

The initial list was based on published formula lists and extended through review of historical product information and prescribing descriptions. The CMPA list was derived by applying the exclusions in `analysis_settings.py` to the full list.

For the main analysis, exposure was defined as at least one prescription for a listed CMPA-management formula before the child's first birthday; a sensitivity analysis required prescriptions on two distinct dates.
