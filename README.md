# Titanic Survival Prediction

## Overview
This project analyzes the Titanic passenger dataset to predict survival based on features like class, sex, age, and fare. It walks through data cleaning, exploratory analysis, feature engineering, and comparison of two classification models

## Dataset
The dataset comes from the classic Titanic dataset, containing 891 passenger records with 12 original features including class, sex, age, fare, and survival outcome.


## Key Findings (EDA)
- **Sex was the strongest predictor of survival**: women survived at 74.2% vs. 18.9% for men, reflecting the "women and children first" evacuation protocol.
- **Passenger class mattered significantly**: 1st class passengers survived at 62.9%, dropping to 47.3% (2nd class) and 24.2% (3rd class) — likely due to cabin proximity to lifeboats and boarding priority.
- **Missing data handling**: `Cabin` was dropped (77% missing), while `Age` (mean imputation) and `Embarked` (mode imputation) were filled in rather than discarded, since most of their data was intact.

## Approach
Good. Now let's do Approach and Results together, since they flow naturally from each other.
Paste this under ## Approach:
markdown
## Approach
1. **Data Cleaning**: Dropped `Cabin` (77% missing). Imputed missing `Age` values with the column mean, and missing `Embarked` values with the mode.
2. **Feature Engineering**: Encoded `Sex` as binary (0/1) and one-hot encoded `Embarked`. Dropped non-predictive columns (`PassengerId`, `Name`, `Ticket`).
3. **Modeling**: Split data 80/20 into train/test sets. Trained and compared two classifiers:
   - Logistic Regression (baseline, interpretable)
   - Random Forest (100 trees, higher capacity)
4. **Interpretability**: Examined Logistic Regression coefficients to validate that the model's learned patterns matched the EDA findings.

## Results
| Model | Accuracy |
|---|---|
| Logistic Regression | 81.01% |
| Random Forest | 81.56% |

Both models significantly outperformed the majority-class baseline (~61%, i.e. predicting everyone died). Random Forest performed marginally better, but Logistic Regression's coefficients offered clearer interpretability — confirming `Sex` (strongest positive predictor) and `Pclass` (strongest negative predictor) as the dominant survival factors, consistent with the EDA findings.

## Tech Stack
 Python 3.9
- pandas, scikit-learn
- Jupyter Notebook

## How to Run
[1. Clone this repo:
```bash
   git clone https://github.com/Ulfath16/Titanic-Project.git
   cd Titanic-Project
```
2. Install dependencies:
```bash
   pip install pandas scikit-learn jupyter joblib
```
3. Launch the notebook:
```bash
   jupyter notebook
```
4. Open `01_Explore_Titanic.ipynb` and run all cells.