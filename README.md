# Credit Risk Analysis — Alteryx

Predicting loan creditworthiness using a three-model comparison pipeline built in Alteryx Designer.

---<img width="1901" height="1001" alt="workflow_full_redacted" src="https://github.com/user-attachments/assets/92e1391a-2a92-47d3-98c3-02a483a1453a" />


## Business Problem

A lending institution needs to classify applicants as **creditworthy** or **non-creditworthy** before approving loans. Manual review is slow and inconsistent. This project automates that classification using machine learning, and compares three models to identify which best generalises to new applicants.

---

## Dataset

**German Credit Dataset** — a classic benchmark for credit risk classification.

| Property | Detail |
|---|---|
| Records | 1,000 loan applicants |
| Features | 21 (account balance, credit duration, payment history, savings, employment, loan purpose, age, demographics) |
| Target | `Creditability` — Creditworthy / Non-Creditworthy |
| Source | UCI Machine Learning Repository (Statlog dataset) |

---

## Workflow — Seven Stages

### 1. Data Profiling
Field Summary Report across all 21 fields — null counts, distributions, and value frequencies.

### 2. Feature Selection
Select tool retains 14 predictors. Dropped: Telephone, Foreign Worker, Duration in Current Address, Type of Apartment, No. of Dependents.

### 3. Categorical Recoding
First Formula tool consolidates sparse categories to reduce noise:
- Account Balance: category 4 recoded to 3
- Payment Status: codes 0–1 merged, codes 3–4 merged
- Purpose: 10 categories collapsed to 4 (New Car, Used Car, Home Related, Other)

### 4. Label Decoding
Second Formula tool converts numeric codes to readable labels — e.g. Account Balance `1` → "No Account", `2` → "None", `3` → "Some Balance".

### 5. Sample Creation
Create Samples tool: **60% estimation / 20% validation / 20% holdout** (random seed = 10 for reproducibility).

### 6. Three Models — Parallel
All three run on the same estimation set simultaneously:

| Model | Key Settings |
|---|---|
| Logistic Regression | 14 predictors, logit link, no regularisation |
| Random Forest | 200 trees, max depth 10, node size 5 |
| Boosted Model (GBM) | 4,000 trees, 5-fold CV, Bernoulli distribution, shrinkage 0.002 |

### 7. Model Comparison + Scoring
Model Comparison tool evaluates all three on the holdout set (accuracy, AUC, lift). Score tool applies the winning model. Final output: count and percentage of creditworthy vs non-creditworthy applicants.

---

## Tools & Skills Demonstrated

- **Alteryx Designer** — end-to-end workflow: data prep, feature engineering, modelling, comparison
- **Predictive Tools** — Logistic Regression, Random Forest, Boosted Model, Model Comparison, Score
- **Feature engineering** — categorical consolidation, label decoding, feature selection
- **Model evaluation** — holdout testing, AUC, lift charts

---

## How to Run

1. Open `workflow/Credit_analysis.yxmd` in Alteryx Designer (version 2024.1 or later)
2. Update the input file path in the DbFileInput tool to point to `data/german_credit.csv`
3. Run the workflow — outputs appear in the Browse tools and Model Comparison report

---

## File Structure

```
credit-risk-analysis-alteryx/
├── README.md
├── workflow/
│   └── Credit_analysis.yxmd       # Alteryx workflow
├── data/
│   └── german_credit.csv          # Add dataset here
├── screenshots/
│   ├── workflow_canvas.png        # Add from Alteryx Designer
│   └── model_comparison.png       # Add from model comparison output
└── docs/
    └── methodology.md             # Extended methodology notes
```

---

## Author

**Sadia Saad Yusuf** — Chartered Accountant | Financial Data Analyst
[LinkedIn](https://www.linkedin.com/in/sadia-saad-yusuf) · [GitHub](https://github.com/sadia-yusuf)
