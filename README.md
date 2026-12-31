
# Credit Default Prediction | Lending Club

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

## 📌 Project Overview

Can we predict whether a borrower will default on a loan using information available when the loan is issued?

This project investigates credit risk using Lending Club loan data. The objective is to develop logistic regression models, evaluate their predictive performance, and understand how borrower and loan characteristics relate to default risk.

## 🎯 Business Problem

Loan defaults create financial losses for lenders.

Identifying borrowers with higher default risk can help financial institutions improve credit risk assessment and lending decisions.

This project explores how statistical modeling can support more informed lending decisions.

## 📊 Dataset

- Source: Lending Club (Kaggle)
- Period: 2007–2018 Q4
- Observations: 618,584 completed 36-month loans
- Default rate: 13.9%

The analysis focuses on accepted, completed 36-month loans issued up to 2015.

**Target variable:** Loan default

Default is defined as loans with a status of `Charged Off` or `Default`.

## 🔍 Methodology

### 1. Data Preparation

- Selected completed 36-month loans.
- Removed information recorded after loan origination to prevent data leakage.
- Handled missing values.
- Capped extreme values using training data only.

### 2. Model Development

Three logistic regression specifications were compared:

| Model | Features |
|---|---|
| Model 1 | Numeric borrower and loan characteristics |
| Model 2 | Model 1 + home ownership, loan purpose and employment length |
| Model 3 | Model 2 + Lending Club interest rate |

### 3. Model Validation

- Training period: Loans issued up to 2014.
- Testing period: Loans issued in 2015.
- Evaluation metrics: ROC-AUC and Gini coefficient.

## 📈 Results

### Model Performance

| Model | ROC-AUC | Gini |
|---|---:|---:|
| Model 1 | 0.64 | 0.28 |
| Model 2 | 0.65 | 0.31 |
| Model 3 | 0.69 | 0.37 |

Model 3 achieved the highest ROC-AUC after including the interest rate.

### Credit Risk Segmentation

Using Model 2, actual default rates across the 2015 test loans ranged from:

- Lowest-risk tenth: 4.6%
- Highest-risk tenth: 28.4%

This demonstrates that the model can distinguish groups with different observed levels of credit risk.

## 💡 Key Findings

1. Adding categorical borrower characteristics improved model performance.
2. Including interest rate further increased ROC-AUC.
3. Predicted risk scores helped differentiate borrowers with different observed default rates.
4. The models demonstrated useful but moderate predictive performance.

## ⚠️ Limitations

- The analysis includes only accepted and completed 36-month loans.
- Predictive performance remains modest.
- Model 1 underestimated the actual 2015 default rate.
- Results may not generalize to other lending institutions or periods.

## 🛠️ Technologies

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Logistic Regression

## ▶️ How to Run

1. Download the Lending Club dataset from Kaggle.
2. Place the CSV file alongside the notebook.
3. Install the required libraries:

```bash
pip install pandas matplotlib scikit-learn notebook
```

4. Open `lending_club_default.ipynb`.
5. Run the notebook cells.

## 📂 Repository Structure

```text
credit-default-prediction/
│
├── README.md
└── lending_club_default.ipynb
```

## 👨‍💻 Author

**Dagmawi Yosef Asagid**

MSc Computer Science and Econometrics

GitHub: https://github.com/dag-arch

LinkedIn: https://www.linkedin.com/in/dagmawi-yosef-171887304/
