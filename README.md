# Flight Delay Prediction

Predicting whether a US domestic flight will be delayed by 15 minutes or more, using only information available before departure.

Group project for Programming for Data Science at UT Dallas.

## Data

US Bureau of Transportation Statistics On Time Performance data for 2024. The analysis uses a 15% sample, about 1 million flights. The data is not included here. You can download it from https://www.transtats.bts.gov/

## Results

| Model | Accuracy | Precision | Recall | ROC AUC |
|---|---|---|---|---|
| Logistic Regression | 0.793 | 0.391 | 0.004 | 0.658 |
| Random Forest | 0.798 | 0.631 | 0.051 | 0.716 |
| XGBoost | 0.803 | 0.625 | 0.113 | 0.730 |

XGBoost ranked flights best, though it only catches about 11% of delays at the default threshold. Departure hour and month were the strongest predictors.

## Run it

1. `pip install jupyter pandas numpy matplotlib seaborn scikit-learn xgboost tabulate`
2. Download the BTS data and set `DATA_PATH` near the top of the notebook
3. Open `Flight_Delay_Analysis.ipynb` and run all cells

## Team

Tejasva Raje Deshmukh, Ivin Anil, Mohak V Kedia, Raji Sivani Murugesan
