# Hotel Booking Demand | Python Exploratory Data Analysis

![Executive overview of hotel booking analysis](05_Portfolio_Assets/Hotel_Booking_EDA_Overview.png)

An end-to-end exploratory data analysis of **119,390 historical hotel booking records** to understand booking cancellations, customer behaviour, seasonal demand, pricing patterns and estimated accommodation booking value. Completed as Task 5 of a Data Analyst internship.

**Author:** Adarsh Yadav  
**Domain:** Hospitality and tourism  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Google Colab

## Project objectives

- Identify booking characteristics associated with cancellations and prioritize commercially important customer segments.
- Compare City Hotel and Resort Hotel performance, booking lead times, repeat guest behaviour and pricing.
- Examine historical scheduled-arrival demand, seasonality and geographical market concentration.
- Assess missing data, potential duplicates, anomalies, skewness, outliers and numerical relationships.
- Translate exploratory evidence into practical business recommendations and illustrative cancellation-reduction scenarios.

## Key findings

| Metric | Result |
|---|---:|
| Booking records | 119,390 |
| Cancelled booking records | 44,224 |
| Overall cancellation rate | 37.04% |
| Average daily rate | €101.83 |
| Average lead time | 104.01 days |
| Average stay duration | 3.43 nights |
| Repeat guest booking rate | 3.19% |
| Estimated accommodation booking value | €42.72M |
| Estimated cancelled booking value | €16.73M (39.15%) |

- **Hotel type:** City Hotel accounted for 79,330 bookings and had a 41.73% cancellation rate, compared with 27.76% for Resort Hotel.
- **Lead time:** cancellation rates ranged from 9.63% for bookings made 0–7 days in advance to 57.01% for those made more than 180 days in advance.
- **Repeat guests:** repeat guest bookings had a 14.49% cancellation rate versus 37.79% for non-repeat guest bookings.
- **Market segment:** Online TA represented the largest estimated cancelled booking value among segments with at least 100 bookings, at €10.23M.
- **Demand:** May 2017 had the highest monthly scheduled-arrival booking volume (6,313 records); spring had the highest average bookings per observed month.
- **Geography:** Portugal (PRT) accounted for 40.70% of all booking records.
- **Statistical exploration:** lead time had the strongest absolute Pearson correlation with cancellation status among the selected numerical variables (r = 0.2931). Maximum VIF was 1.200 among the selected explanatory variables.

Estimated booking value is ADR × stay nights, not verified revenue or financial loss. These are descriptive associations, not causal estimates.

## Analytical workflow

1. Import and inspect the original dataset using `head()`, `info()`, `describe()` and `value_counts()`.
2. Audit missing values, exact duplicate rows and business anomalies; preserve the original records and document treatment decisions.
3. Engineer 12 business features, including total guests, stay nights, estimated booking value, arrival dates, lead-time bands and guest segments.
4. Calculate business KPIs and descriptive statistics.
5. Conduct univariate, bivariate and multivariate EDA using histograms, boxplots, scatterplots, pairplots and correlation heatmaps.
6. Evaluate skewness, IQR outlier flags, a log transformation and multicollinearity (VIF).
7. Explore monthly trends, seasonal demand, pricing, countries and cancellation exposure; develop a sensitivity analysis.
8. Consolidate findings, recommendations, limitations and quality assurance results.

## Selected visualizations

### Cancellation rate by booking lead time
![Cancellation rates by booking lead time](03_Visualizations/14_Lead_Time_Cancellation.png)

### Monthly scheduled-arrival booking trends
![Monthly booking demand trends](03_Visualizations/31_Monthly_Booking_Trends.png)

### Pearson correlation heatmap
![Pearson correlation matrix](03_Visualizations/24_Pearson_Correlation_Heatmap.png)

## Business recommendations

| Priority | Proposed action | Measure of success |
|---|---|---|
| High | Pilot targeted reservation reminders for higher-cancellation segments | Cancellation rate |
| High | Test advance-booking reconfirmation procedures | Cancellation rate by lead time |
| High | Review high-exposure booking channels and agreements | Channel cancellation volume and rate |
| Medium | Evaluate repeat guest and direct booking incentives | Repeat guest booking rate |
| Medium | Align staffing and pricing reviews with historical seasonal demand | Demand and staffing alignment; verified revenue |
| High | Improve booking IDs and transaction-data completeness | Data completeness and accuracy |

**Illustrative scenario:** a 10% relative reduction in cancellations, assuming unchanged booking volume and proportional value retention, would imply approximately 4,422 additional retained bookings and €1.67M in potentially retained estimated booking value. The hypothetical revised cancellation rate is 33.34%. This is not a forecast or guaranteed revenue.

## Repository structure

```text
hotel-booking-demand-eda-python/
├── 01_Data/                 # Original dataset (if redistribution permitted) and attribution
├── 02_Jupyter_Notebook/     # Executed Python notebook
├── 03_Visualizations/       # 38 exported PNG charts
├── 04_Reports/              # 39 CSV tables, executive text summary and PDF report
├── 05_Portfolio_Assets/     # Executive overview graphic
├── requirements.txt        # Recorded analytical library versions
└── README.md
```

- [Jupyter notebook](02_Jupyter_Notebook/Hotel_Booking_Demand_EDA.ipynb)
- [Professional PDF report](04_Reports/Hotel_Booking_Demand_EDA_Report.pdf)
- [Executive findings](04_Reports/Executive_Findings.txt)
- [Business action plan](04_Reports/Strategic_Business_Action_Plan.csv)
- [Quality assurance report](04_Reports/Quality_Assurance_Report.csv)
- [Dataset source and attribution](01_Data/DATASET_SOURCE.md)

## Reproduce the analysis

1. Download `hotel_bookings.csv` from the dataset link below (or use the attributed repository copy, if provided).
2. Open the notebook in Google Colab and upload the CSV to the runtime so it is available at `/content/hotel_bookings.csv`.
3. The recorded library versions are available in `requirements.txt`. If necessary, install compatible versions in a fresh environment; the notebook was originally executed in Colab.
4. Run the notebook sequentially from the beginning. The output directory `/content/EDA_Outputs` is generated during execution.
5. The final download cell is Colab-specific. For local Jupyter, adapt the `/content/` paths and omit the `google.colab.files` download call.

## Quality assurance and limitations

The saved execution reports 14/14 passing validation checks, 53 final analytical columns and no record loss. The archive contains 38 PNG charts and 39 CSV tables. These checks do not establish independent reproducibility. Potential exact duplicates were retained because unique booking identifiers are unavailable. Missing intermediary and children data were preserved with flags; negative ADR was excluded from the cleaned pricing variable. Certain visualizations use reproducible samples or clipped ranges for readability. The historical data cover two hotels, not the entire industry. Uneven period coverage, unavailable room capacity and incomplete transaction data limit forecasting, occupancy, RevPAR and actual revenue conclusions.

## Dataset source and attribution

- Kaggle distribution: [Hotel Booking Demand — Jesse Mostipak](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand).
- Original publication: Antonio, N., de Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49. [DOI: 10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126).
- Original data publication is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Confirm the specific Kaggle distribution's license before publicly redistributing the raw CSV.
- Coverage: scheduled arrivals from July 2015 to August 2017, two hotels in Portugal. The original CSV is preserved separately; transformations are documented in the notebook.
