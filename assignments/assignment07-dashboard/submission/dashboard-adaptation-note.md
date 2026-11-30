# Dashboard Adaptation Note

## Audience

Public-health analysts preparing a short briefing on descriptive BMI patterns.

## Dashboard Question

Among adults aged 20–80, how does average BMI vary across NHANES survey cycles for a selected income group?

## Control And Visualization

- Control or interaction: `selected_income`
- Visualization affected: Line chart of average BMI across NHANES survey cycles.
- What changes when the control changes: The summary table, plot title, and plotted BMI values reflect the selected income group after re-rendering.

## Before And After

| Original text | Revised text | Why the revision helps |
|---|---|---|
| Mean BMI | Average BMI (kg/m²) | Uses more accessible language and provides the measurement unit. |
| Cycle | Survey Cycle | Clarifies what the time periods represent. |
| n | Number of Participants | Helps the audience understand the sample size. |

## Test Result

The Quarto dashboard was successfully rendered with Middle Income selected. The summary table and line chart displayed consistent results, and the revised labels and caption were readable.

## Limitation

The results are descriptive and unweighted and should not be interpreted as nationally representative or causal.

## Privacy Check

The preview presents only aggregate BMI summaries and participant counts. All displayed survey cycles for the Middle Income group have more than 1,000 participants. No row-level records or causal claims are presented.