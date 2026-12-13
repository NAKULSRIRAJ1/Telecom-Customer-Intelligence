# Telecom Customer Intelligence - UC05 Plan Fit & Retention

Which customers should NovaLink Mobile's retention team review first, when they can only review **8%** of eligible customers?

This repo has one notebook that goes from the raw 600,000-line JSON file to a ranked review queue, with cleaning, statistics, classical ML, an MLP and a sponsor summary.

## How to run

**Google Colab**
1. Open `UC05_Telecom_Plan_Fit_Analysis.ipynb` in Colab (File -> Open notebook -> GitHub, paste this repo's link).
2. Upload `data/UC05_Telecom_Plan_Fit_Unclean_600k.zip` in the Files panel and wait for the upload to finish.
3. Runtime -> Run all (about 6-8 minutes on CPU).

**Jupyter / Anaconda**
```
pip install -r requirements.txt
jupyter notebook UC05_Telecom_Plan_Fit_Analysis.ipynb
```
Keep the `data/` folder next to the notebook. The notebook unzips the data itself.

## Repo layout
| Path | What it is |
|---|---|
| `UC05_Telecom_Plan_Fit_Analysis.ipynb` | the analysis notebook |
| `data/UC05_Telecom_Plan_Fit_Unclean_600k.zip` | raw data (zipped, 26 MB) |
| `requirements.txt` | Python packages |
| `outputs/` | review queue and plan-fit list (CSV) |
| `reports/sponsor_summary.md` | sponsor summary |

## Project parts

### Part 1 - Intake, cleaning and SQL
Business question and framing prompt, HTTP GET intake from a local server, schema check, duplicate removal (600,000 -> 592,800 rows), label standardisation, numeric range checks with a data-quality log, and SQL practice on a 50k sample.

### Part 2 - KPIs, EDA and statistics
KPI tables with defined denominators, charts with group sizes, a signal audit of which columns move churn, a 95% CI for the churn rate, the Annual vs Month-to-month z-test and a test of the plan-fit idea.

### Part 3 - Modelling
Time-based split (Jan-Aug / Sep-Oct / Nov-Dec) with leakage checks, a score card baseline, logistic regression, decision tree, random forest, boosted trees, KMeans segments, next-month data regression with honest baselines, and a small Keras MLP over 3 seeds.

### Part 4 - Decision, error analysis and summary
Bootstrap model choice, calibration, one-time test on Nov-Dec, the 8% review queue with cost and save-rate analysis, capacity curve, error analysis by group, reason codes for staff routing, a plan-fit list, model card and the sponsor summary.

## Results (Nov-Dec test months)
- Model: logistic regression (ties the MLP, beats trees/forest/boosting on validation)
- Test ROC-AUC 0.743
- 8% queue: 8,411 customers, 4,353 of them churn (51.8% vs 17.1% base rate, 3.0x lift), 24% of all churners reached
- Churn is driven by service experience (satisfaction, support contacts, dropped calls, late bills, contract), not plan fit
- Full write-up: `reports/sponsor_summary.md`
