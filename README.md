
# MTA Daily Ridership: What the Data Tells Us

## About this project

For this project, I worked with daily public transportation data published by the Metropolitan Transportation Authority (MTA). I wanted to explore how subway ridership changed over time, how it moved alongside other transport services, and whether a regression model could estimate daily subway passenger numbers from the information in the dataset.

I used Python to prepare the data, explore patterns, create visualizations, and compare four regression models. The analysis covers **1 March 2020 to 31 October 2024**.

One important point about the modelling: the notebook estimates subway ridership using features from the same day. It is a regression exercise, not a complete system for predicting ridership several days or weeks in advance.

## What I set out to do

- Get familiar with the dataset and check its quality.
- Prepare the date field and create useful calendar columns.
- Look for unusual values in selected traffic and ridership columns.
- Explore daily, monthly, yearly, and weekday ridership patterns.
- Check how subway ridership relates to other transport measures.
- Train a few regression models and compare their results.

## Dataset at a glance

The notebook reads `MTA_Daily_Ridership.csv`.

| Detail | Information |
|---|---|
| Original records | 1,706 daily rows |
| Original columns | 15 |
| Date range | 1 March 2020 – 31 October 2024 |
| Missing values | None reported in the original dataset |
| Value to estimate | `Subways_Total_Estimated_Ridership` |

The dataset includes estimated ridership for the subway, bus, LIRR, Metro-North, and Staten Island Railway. It also contains Access-A-Ride scheduled trips, Bridges and Tunnels traffic, and percentages comparing activity with pre-pandemic levels.

## How I worked through the data

### 1. Getting the data ready

I loaded the CSV with Pandas and checked the columns, data types, and missing values. I converted `Date` into a datetime field and shortened some of the long column names to make the notebook easier to work with.

### 2. Checking unusual values

I used the Interquartile Range (IQR) rule to filter outliers in two columns:

- `Staten_Island_Railway_Total_Estimated_Ridership`
- `Bridges_and_Tunnels_Total_Traffic`

The rule identifies values below `Q1 - 1.5 × IQR` or above `Q3 + 1.5 × IQR`. After applying both filters, the notebook contained **1,529 rows**—177 fewer than the original dataset. This describes what the notebook did; it does not prove that every removed value was an error.

### 3. Creating useful features

I created `Year`, `Month`, `Day`, and `Day_of_Week` from the date. I also added `Is_Weekend`, with Saturday and Sunday marked as 1 and weekdays as 0.

To get a combined view of other public transport use, I created `Total_Other_Transit_Ridership`. It is the sum of bus, LIRR, Metro-North, Access-A-Ride, and Staten Island Railway counts.

### 4. Exploring the data

The exploratory analysis includes:

- A histogram of subway ridership and histograms for selected numerical fields.
- A correlation heatmap to review relationships between numerical variables.
- Average subway ridership by day of the week.
- Monthly and yearly average ridership.
- A line chart showing daily subway ridership over time.
- A comparison of average ridership across subway, bus, LIRR, and Metro-North.

## A few findings that stood out

### Other rail services move closely with subway ridership

The strongest positive correlations in the notebook's selected results were Metro-North (**0.9528**) and LIRR (**0.9511**). `Is_Weekend` had a negative correlation of **-0.5274**.

These figures show relationships in this dataset; they do not tell us that one transport service causes changes in another.

| Feature | Correlation with subway ridership |
|---|---:|
| Metro-North ridership | 0.9528 |
| LIRR ridership | 0.9511 |
| Total other transit ridership | 0.9213 |
| Staten Island Railway ridership | 0.9200 |
| Access-A-Ride scheduled trips | 0.8771 |
| Bus ridership | 0.8367 |
| Bridges and Tunnels traffic | 0.6810 |
| Is_Weekend | -0.5274 |

### Monthly averages were not the same throughout the year

May had the highest monthly average in the notebook's grouped calculation, at about **2.89 million passengers per day**. July had the lowest, at about **2.39 million**.

| Month | Average passengers per day |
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

These are averages across the available records for each calendar month, not figures for one particular year.

### The yearly averages increased in the available data

| Year | Average passengers per day |
|---|---:|
| 2020 | 1,408,228 |
| 2021 | 2,190,304 |
| 2022 | 2,817,815 |
| 2023 | 3,154,622 |
| 2024 | 3,247,762 |

The averages rise from 2020 to 2024. There is a limitation to keep in mind: the dataset starts in March 2020 and ends in October 2024, so 2020 and 2024 are partial years.

## Regression: which model performed best?

I used `Subways_Total_Estimated_Ridership` as the target. The notebook leaves out the target, `Date`, and `Subways_Percent_of_Comparable_Pre_Pandemic_Day` from the input features. It label-encodes `Day_of_Week` and uses an 80/20 random train-test split.

I compared four models:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)

Here are the results saved in the notebook:

| Model | Test R² | 10-fold CV mean R² | MAE (passengers) |
|---|---:|---:|---:|
| Linear Regression | 97.77% | 0.7331 | 99,436.88 |
| Decision Tree Regressor | 97.24% | 0.8736 | 108,442.35 |
| **Random Forest Regressor** | **98.68%** | **0.9088** | **77,074.30** |
| SVR | -0.37% | -3.5844 | 835,709.11 |

Based on these saved results, **Random Forest was the strongest of the four models**. It had the highest test R², the highest average cross-validation R², and the lowest MAE. SVR performed poorly in this experiment; its negative test R² means it did worse than a simple baseline that predicts the average target value.

The notebook calculates MSE and RMSE, but their numerical results were not saved in the outputs. I have left those values out rather than guessing.

## What I would improve next

There are a few things I would revisit before treating this as a real-world forecasting model:

1. **Keep the dates in order when testing.** The notebook uses a random split. A chronological split and `TimeSeriesSplit` would give a more realistic check of performance on later dates.
2. **Be clear about when a prediction is made.** Several inputs are same-day transport counts. Those values may not be available if the aim is to predict subway ridership ahead of time.
3. **Check overlapping information.** `Total_Other_Transit_Ridership` is calculated from transport columns that are also included as inputs. I would compare results with and without this combined feature.
4. **Scale features for SVR.** I would test `StandardScaler` in a Scikit-learn pipeline and tune the SVR settings.
5. **Tune the Random Forest model.** Parameters such as `n_estimators`, `max_depth`, `min_samples_split`, and `min_samples_leaf` are worth testing.
6. **Report every metric consistently.** I would print MAE, MSE, RMSE, and R² for each model on the same test period.
7. **Check feature availability and leakage.** Every input should be available at the time a prediction is meant to be made.

## What I learned

This project gave me practical experience with the full flow of a data analysis task: inspecting raw data, cleaning it, creating features, exploring patterns with charts, and comparing machine learning models. It also showed me why a high model score needs context. The Random Forest result is promising for this notebook's test setup, but a time-based evaluation is needed before making claims about future ridership prediction.

## Tools used

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn

## Run the notebook

Keep `MTA_Daily_Ridership.ipynb` and `MTA_Daily_Ridership.csv` in the same folder.

Install the libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open `MTA_Daily_Ridership.ipynb` and run the cells in order.

## Project files

```text
.
├── MTA_Daily_Ridership.ipynb
├── MTA_Daily_Ridership.csv
├── README_MTA_Daily_Ridership.md
└── MTA_Daily_Ridership_Project_Report.pdf
```

## Author

Add your name, contact details, and repository link here.
