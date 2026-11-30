# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified |
|---|---|---|---|
| College graduates had the lowest average waist circumference (96.3 cm), compared with HS or Less (99.8 cm) and Some College (99.9 cm). | Code output | Results: `education_summary` table and bar chart | Yes |
| Of the 57,137 records for adults aged 20–80, 53,959 had complete waist circumference and education information. | Code output | Methods: `missingness` table; Results: participant counts in `education_summary` | Yes |
| The classroom dataset is derived from CDC/NCHS NHANES public-use data. | Citation | Data Source section and `cdc-nhanes` in `references.bib` | Yes |
| The results are unweighted and descriptive and do not establish causality. | Limitation | Methods, grouped summary code, and Limitations section | Yes |

## Notes

The interpretation was limited to descriptive differences between education groups. Causal claims and claims of statistical significance were avoided because the analysis did not include adjustment for other variables or statistical significance testing.