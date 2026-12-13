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

## Project parts

### Part 1 - Intake, cleaning and SQL
Business question and framing prompt, HTTP GET intake from a local server, schema check, duplicate removal (600,000 -> 592,800 rows), label standardisation, numeric range checks with a data-quality log, and SQL practice on a 50k sample.

### Part 2 - KPIs, EDA and statistics
KPI tables with defined denominators, charts with group sizes, a signal audit of which columns move churn, a 95% CI for the churn rate, the Annual vs Month-to-month z-test and a test of the plan-fit idea.

### Part 3 - Modelling
Time-based split (Jan-Aug / Sep-Oct / Nov-Dec) with leakage checks, a score card baseline, logistic regression, decision tree, random forest, boosted trees, KMeans segments, next-month data regression with honest baselines, and a small Keras MLP over 3 seeds.

*Status: part 3 of 4 done.*
