# Titanic Dataset EDA and Data Cleaning

This project performs exploratory data analysis and preprocessing on the classic Titanic dataset using pandas, NumPy, seaborn, matplotlib, scikit-learn, and SciPy.

## What this notebook does

- Loads `titanic.csv` into a pandas DataFrame.
- Performs basic exploration: `head()`, `info()`, `describe()`.
- Handles missing values:
  - Fills `Age` with the median.
  - Fills `Embarked` with the mode.
  - Drops the `Cabin` column.
- Visualizes the data:
  - Survival count plot.
  - Age distribution histogram with KDE.
  - Correlation heatmap for numerical features.
- Checks for:
  - Missing values.
  - Duplicate rows.
  - Unique values and value counts (`Embarked`, `Pclass`).
- Feature engineering:
  - Creates `Family_size = SibSp + Parch`.
- Standardizes numeric features:
  - Scales `Age` and `Fare` using `StandardScaler`.
- Detects outliers in `Fare` using z-scores.

The final dataset is cleaned, standardized, and ready for downstream modeling.

## Files

- `titanic_eda.ipynb` – main analysis notebook.
- `titanic.csv` – Titanic dataset file.
- `requirements.txt` – Python dependencies.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/titanic-eda.git
   cd titanic-eda
