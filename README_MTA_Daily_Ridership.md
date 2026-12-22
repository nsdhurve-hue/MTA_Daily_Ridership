# MTA Daily Ridership Analysis and Regression Modelling

## Project Overview
This project explores daily public transportation ridership data from the Metropolitan Transportation Authority (MTA). It uses Python for data cleaning, feature engineering, exploratory data analysis (EDA), visualization, and regression-model comparison.

The notebook's target variable is **`Subways_Total_Estimated_Ridership`**.

> **Scope note:** The notebook covers records from March 1, 2020 through October 31, 2024. The notebook does not contain a complete future-forecasting workflow; its regression models estimate same-day subway ridership from other same-day transportation and calendar features.

## Objectives
- Inspect and clean daily ridership data.
- Convert the date field and create calendar-based features.
- Detect and remove outliers using the IQR method for selected columns.
- Explore ridership distributions, correlations, weekday patterns, and monthly/yearly trends.
- Train and compare regression models.
- Evaluate models using R², cross-validation R², and MAE (with MSE/RMSE also calculated in the notebook).

## Dataset
The notebook reads a CSV file named `MTA_Daily_Ridership.csv`.

Original data:
- **Rows:** 1,706
- **Columns:** 15
- **Date range:** 2020-03-01 to 2024-10-31
- **Missing values:** No missing values were reported in the original dataset.

Main fields include:
- Date
- Subway, bus, LIRR, and Metro-North total estimated ridership
- Comparable pre-pandemic-day percentages for transport modes
- Access-A-Ride scheduled trips and percentage
- Bridges and Tunnels total traffic and percentage
- Staten Island Railway ridership and percentage

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Workflow

### 1. Data loading and inspection
The notebook loads the CSV with Pandas, checks data types, reviews columns, and checks missing values.

### 2. Cleaning and outlier handling
- Converts `Date` to datetime.
- Renames long column names to easier-to-use names.
- Applies the IQR rule to `Staten_Island_Railway_Total_Estimated_Ridership`.
- Applies the IQR rule to `Bridges_and_Tunnels_Total_Traffic`.
- After these two filters, the notebook shows **1,529 rows**.

The IQR limits are:
- Lower bound = Q1 − 1.5 × IQR
- Upper bound = Q3 + 1.5 × IQR
- IQR = Q3 − Q1

### 3. Feature engineering
The notebook creates:
- `Year`
- `Month`
- `Day`
- `Day_of_Week`
- `Is_Weekend` (1 for Saturday/Sunday, 0 otherwise)
- `Total_Other_Transit_Ridership`, calculated as the sum of bus, LIRR, Metro-North, Access-A-Ride, and Staten Island Railway counts.

### 4. Exploratory Data Analysis
The notebook includes:
- Subway ridership histogram.
- Histograms for subway, bus, LIRR, and Metro-North ridership and comparable-day percentages.
- Correlation matrix and heatmap.
- Average subway ridership by day of week.
- Monthly and yearly average subway ridership.
- Daily subway ridership line chart.
- Average ridership comparison across subway, bus, LIRR, and Metro-North.

### 5. Regression modelling
The target is `Subways_Total_Estimated_Ridership`.

The notebook excludes the target, `Date`, and `Subways_Percent_of_Comparable_Pre_Pandemic_Day` from X. It label-encodes `Day_of_Week` and uses a random 80/20 train-test split. The notebook evaluates:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)

## EDA Findings

### Correlation with subway ridership
Selected Pearson correlations reported by the notebook:

| Feature | Correlation |
|---|---:|
| Metro-North total estimated ridership | 0.9528 |
| LIRR total estimated ridership | 0.9511 |
| Total other transit ridership | 0.9213 |
| Staten Island Railway total estimated ridership | 0.9200 |
| Access-A-Ride scheduled trips | 0.8771 |
| Bus total estimated ridership | 0.8367 |
| Bridges and Tunnels total traffic | 0.6810 |
| Is_Weekend | -0.5274 |

These are associations, not evidence of causation.

### Average monthly subway ridership
Values below are means across the available filtered records for each calendar month, in passengers per day:

| Month | Mean ridership |
|---|---:|
| January | 2,562,117 |
| February | 2,702,111 |
| March | 2,779,700 |
| April | 2,771,312 |
| May | 2,889,468 |
| June | 2,698,219 |
| July | 2,387,707 |
| August | 2,447,782 |
| September | 2,710,013 |
| October | 2,866,037 |
| November | 2,747,368 |
| December | 2,703,644 |

May has the highest monthly mean in this calculation; July has the lowest.

### Average yearly subway ridership
| Year | Mean ridership |
|---|---:|
| 2020 | 1,408,228 |
| 2021 | 2,190,304 |
| 2022 | 2,817,815 |
| 2023 | 3,154,622 |
| 2024 | 3,247,762 |

The yearly means increase over the years shown. Note that 2020 and 2024 are partial-year periods in this dataset, so the averages should be interpreted in that context.

## Regression Model Results

The following values are the outputs saved in the notebook. R² test values are shown as percentages.

| Model | Test R² | 10-fold CV mean R² | MAE (passengers) |
|---|---:|---:|---:|
| Linear Regression | 97.77% | 0.7331 | 99,436.88 |
| Decision Tree Regressor | 97.24% | 0.8736 | 108,442.35 |
| Random Forest Regressor | **98.68%** | **0.9088** | **77,074.30** |
| SVR | -0.37% | -3.5844 | 835,709.11 |

### Model selection
Random Forest has the highest reported test R², the highest reported cross-validation mean R², and the lowest MAE. It is therefore the strongest model in the notebook's reported comparison.

MSE and RMSE are calculated in the notebook, but their numerical values were not printed or saved as cell outputs. They are not listed here to avoid inventing values.

## Limitations and Recommendations

1. **Random split vs. time order:** The notebook uses a random train-test split. For a time-dependent dataset, use a chronological split to evaluate performance on later dates.
2. **Same-day predictors:** Other transport ridership counts are from the same date as the subway target. This is suitable only if those same-day predictors are available at prediction time. It does not by itself demonstrate forecasting future subway ridership.
3. **Potential feature redundancy:** `Total_Other_Transit_Ridership` is built from other transit count columns that are also retained as predictors. Consider testing models with and without this aggregate feature.
4. **SVR scaling:** SVR is sensitive to feature scale. Try a `StandardScaler` inside a scikit-learn pipeline.
5. **Cross-validation design:** For time-series evaluation, use `TimeSeriesSplit` rather than ordinary shuffled folds.
6. **Hyperparameter tuning:** Tune Random Forest parameters such as `n_estimators`, `max_depth`, `min_samples_split`, and `min_samples_leaf`.
7. **Metric reporting:** Print MAE, MSE, RMSE, and R² for every model using the same test split. Use `r2_score` for the standard R² calculation.

## Conclusion
The notebook demonstrates an end-to-end data analysis workflow: loading and inspecting the data, cleaning, outlier filtering, feature engineering, EDA, visualization, and regression comparison. Random Forest is the best-performing model among the four algorithms based on the saved notebook results. Further validation with chronological splitting and predictors available at forecast time is needed before describing the model as a reliable future-ridership forecasting system.

## How to Run
1. Place `MTA_Daily_Ridership.ipynb` and `MTA_Daily_Ridership.csv` in the same folder.
2. Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open `MTA_Daily_Ridership.ipynb` and run the cells in order.

## Repository Structure

```text
.
├── MTA_Daily_Ridership.ipynb
├── MTA_Daily_Ridership.csv
├── README_MTA_Daily_Ridership.md
└── MTA_Daily_Ridership_Project_Report.pdf
```

## Author
Add your name, contact details, and repository link here.
