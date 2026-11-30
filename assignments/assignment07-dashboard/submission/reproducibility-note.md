# Reproducibility Note

The dashboard uses the cached classroom NHANES CSV dataset, relative file paths, and the `tidyverse` and `knitr` packages.

From the repository root, render the dashboard using:

```bash
quarto render assignments/assignment07-dashboard/submission/dashboard.qmd
```

To reproduce the submitted preview, set `selected_income` to `"Middle Income"` before rendering.