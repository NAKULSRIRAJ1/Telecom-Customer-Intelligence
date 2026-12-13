# Telecom Customer Intelligence
### UC05 – Telecom Customer Plan Fit & Retention

**Which customers should NovaLink Mobile's retention team review first when they can review only 8% of eligible customers?**

Telecom Customer Intelligence is an end-to-end data analytics and machine learning project that identifies customers who may be at risk of churn and prioritizes them for retention review.

The project processes a raw dataset of 600,000 records and follows a complete analytical workflow, including data intake, cleaning, SQL analysis, exploratory data analysis, statistical testing, machine learning, customer segmentation, and business recommendations.

---

## Project Objective

Help NovaLink Mobile's retention team make better use of limited review capacity by identifying and ranking customers with higher churn risk.

The model-generated review queue is a decision-support tool. It helps staff prioritize customers for review; it does not guarantee that contacting a customer will prevent churn.

## Project Workflow

### Part 1 – Data Intake, Cleaning & SQL
- Business problem definition and project framing.
- HTTP GET data intake from a local server.
- Schema validation and data-quality checks.
- Duplicate removal: 600,000 to 592,800 records.
- Label standardization and numeric range validation.
- Data-quality logging and SQL analysis on a 50,000-record sample.

### Part 2 – Business KPIs, EDA & Statistics
- Business KPI tables with clearly defined denominators.
- Exploratory analysis using charts and group-level counts.
- Churn signal analysis across customer and service attributes.
- 95% confidence interval for the churn rate.
- Annual vs. Month-to-month contract z-test.
- Statistical evaluation of the customer plan-fit hypothesis.

### Part 3 – Machine Learning & Customer Segmentation
- Time-based data split:
  - Training: January–August 2025
  - Validation: September–October 2025
  - Testing: November–December 2025
- Leakage checks and baseline model evaluation.
- Logistic Regression, Decision Tree, Random Forest and Boosted Trees.
- KMeans customer segmentation.
- Next-month data usage prediction using regression.
- Keras MLP evaluation across three random seeds.

### Part 4 – Retention Prioritization & Business Recommendations
- Model selection using validation results and bootstrap analysis.
- Probability calibration and final test evaluation.
- Top 8% customer review queue.
- Cost, save-rate and capacity-curve analysis.
- Error analysis across customer groups.
- Reason codes to support staff review.
- Customer plan-fit review list.
- Model Card and Sponsor Summary.

---

## Key Results

*Final test period: November–December 2025.*

| Metric | Result |
|---|---:|
| Selected model | Logistic Regression |
| Test ROC-AUC | 0.743 |
| Customers in 8% review queue | 8,411 |
| Actual churners in queue | 4,353 |
| Churn rate in review queue | 51.8% |
| Overall eligible-customer churn rate | 17.1% |
| Lift over base churn rate | 3.0x |
| Share of all churners reached | 24% |

**Key business observation:** The analysis indicates that churn is more strongly associated with service experience factors such as customer satisfaction, support contacts, dropped calls, late bills and contract type than with plan fit alone.

These findings support prioritizing service-experience signals when reviewing customers.

---

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Database & Querying:** SQL
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras
- **Development Environment:** Jupyter Notebook, Google Colab

## Repository Structure

```text
Telecom-Customer-Intelligence/
│
├── UC05_Telecom_Plan_Fit_Analysis.ipynb
├── data/
│   └── UC05_Telecom_Plan_Fit_Unclean_600k.zip
├── outputs/
│   ├── final_retention_queue.csv
│   └── plan_fit_review.csv
├── reports/
│   └── sponsor_summary.md
├── requirements.txt
└── README.md
```

## How to Run

### Option 1 – Google Colab

1. Open `UC05_Telecom_Plan_Fit_Analysis.ipynb` in Google Colab.
2. Select **File → Open notebook → GitHub** and provide this repository's URL.
3. Upload `data/UC05_Telecom_Plan_Fit_Unclean_600k.zip` using the Files panel.
4. Wait for the upload to finish.
5. Select **Runtime → Run all**.

### Option 2 – Jupyter Notebook / Anaconda

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook UC05_Telecom_Plan_Fit_Analysis.ipynb
```

Keep the `data/` directory alongside the notebook. The notebook handles extraction of the dataset.

**Important:** Run the notebook from the beginning to the end to reproduce the analysis and generated outputs.

## Project Deliverables

- End-to-end analytical Jupyter Notebook.
- Data-quality and exploratory analysis.
- Statistical test results.
- Classification and regression model evaluations.
- Customer segmentation.
- Prioritized 8% retention review queue.
- Customer plan-fit review list.
- Model Card and Sponsor Summary.

## Business Recommendation

Use the model's churn-risk ranking to prioritize the limited 8% customer review capacity. Retention staff should examine the associated service-experience signals and reason codes before deciding on an appropriate intervention.

The model should support human decision-making rather than replace it.

---

**Project:** UC05 – Telecom Customer Plan Fit & Retention  
**Organization:** NovaLink Mobile (Business Scenario)  
**Focus:** Data Analytics | Machine Learning | Customer Churn Prediction | Retention Prioritization