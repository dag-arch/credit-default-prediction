# Credit Default Prediction (Lending Club)

Can we predict whether a borrower will repay a loan, using only information known when the loan was given?

## Data
Lending Club accepted loans, 2007 to 2018 Q4, from Kaggle (`accepted_2007_to_2018Q4.csv`). The file is too large to include here.

I used 618,584 finished 36-month loans issued up to 2015. Default means Charged Off or Default. The default rate is 13.9%.

## Method
- Removed information recorded after the loan was given (data leakage).
- Trained on loans up to 2014 and tested on 2015.
- Filled missing values and capped extremes using the training data only.
- Compared three logistic regression models.

## Results

| Model | Inputs | AUC | Gini |
|---|---|---|---|
| 1 | Numeric borrower and loan details | 0.64 | 0.28 |
| 2 | + home ownership, purpose, job length | 0.65 | 0.31 |
| 3 | + Lending Club's interest rate | 0.69 | 0.37 |

With model 2, actual default on 2015 loans rose from 4.6% in the lowest-risk tenth to 28.4% in the highest.

## Limitations
- Only accepted, finished, 36-month loans.
- Predictive power is modest.
- Model 1 underestimated 2015 risk (13.2% predicted, 14.9% actual).

## How to run
1. Download the CSV from Kaggle and place it next to the notebook.
2. Install the libraries: `pip install pandas matplotlib scikit-learn notebook`
3. Open `lending_club_default.ipynb` and run all cells.
