# Task 01: Python, Data Analysis & Visualization

**Devixo Solutions AI/ML Internship**

## Objective
Understand, clean, analyze and visualize the Titanic passenger data with Python, and find patterns related to survival.

## Dataset
- **Source:** Kaggle, "Titanic - Machine Learning from Disaster", `train.csv` (https://www.kaggle.com/competitions/titanic/data)
- **Size:** 891 rows, 12 columns
- **Description:** one row per passenger.

| Column | Meaning |
|---|---|
| PassengerId | Row identifier |
| Survived | 0 = died, 1 = survived |
| Pclass | Ticket class (1, 2, 3) |
| Name, Sex, Age | Passenger details |
| SibSp | Siblings and spouses aboard |
| Parch | Parents and children aboard |
| Ticket, Fare, Cabin | Ticket number, fare paid, cabin number |
| Embarked | Port: C = Cherbourg, Q = Queenstown, S = Southampton |

## Technologies
Python 3, Google Colab, Jupyter Notebook

## Libraries
Pandas, NumPy, Matplotlib, Seaborn

## Workflow
1. Data understanding
2. Cleaning (invalid values, missing values, duplicates, names and types)
3. EDA and statistics (descriptive statistics, IQR outliers, correlation)
4. Ten visualizations
5. Summary of results

## Findings
- **Data quality:** 891 rows. Missing: Cabin 687 (77.10%), Age 177 (19.87%), Embarked 2 (0.22%); all handled. No duplicates removed and no invalid values found (15 zero fares kept).
- **Key statistics:** Age mean 29.11, median 26.00 (after filling). Fare mean 32.20, median 14.45, maximum 512.33.
- **Survival patterns:** 38.38% overall; women 74.2%, men 18.9%; 1st class 62.96%, 2nd 47.28%, 3rd 24.24%; children up to 12: 57.97%.
- **Correlations with survival:** passenger class -0.34, cabin recorded 0.32, fare 0.26, age -0.06. These show association, not cause.

## How to Run
**Google Colab**
1. Upload `notebook/Task_01_Data_Analysis.ipynb` to Colab.
2. Click **Runtime > Run all**.
3. Upload `train.csv` when asked.
4. Download the results zip when prompted and copy the final summary.

**Local:** place `train.csv` in `dataset/`, then run the notebook from the `notebook/` folder in Jupyter.

## Project Structure
```
Task_01_AI_ML/
├── dataset/
│   └── train.csv
├── notebook/
│   └── Task_01_Data_Analysis.ipynb
├── images/
│   └── visualization_01.png ... visualization_10.png
├── report/
│   └── Task_01_Report.pdf
└── README.md
```

## Author
Asfandyar Khan,
