# Covid-19 global data analysis 🦠

Exploratory data analysis on **321 country-level records** of Covid-19 data as of April 29, 2020 — examining confirmed cases, deaths, recoveries, and mortality rates across 187 regions worldwide.

---

## Project overview

This project analyses a global Covid-19 snapshot dataset to answer key questions:
- Which countries had the highest confirmed cases at this point in the pandemic?
- How do death rates differ between countries?
- What is the mortality rate (Deaths / Confirmed) across different regions?
- Which countries had the best recovery rates relative to confirmed cases?
- How does the US compare to European nations in case and death counts?

---

## Dataset

| Property | Detail |
|---|---|
| Source | Covid-19 Dataset (Kaggle) |
| Rows | 321 records |
| Columns | 6 (Date, State, Region, Confirmed, Deaths, Recovered) |
| Snapshot date | April 29, 2020 |
| Coverage | 187 countries/regions |

---

## Tools & libraries

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-teal)
![NumPy](https://img.shields.io/badge/NumPy-1.24-yellow)

---

## Key findings

- **The US had the highest confirmed cases** (299,691) as of April 29, 2020 — more than Spain and Italy combined
- **Italy had the highest death count** (27,682) among individual countries at this snapshot
- **Germany showed a notably low mortality rate** (~4%) compared to Italy (~13.6%) despite high case counts
- **Spain had the highest recoveries** (132,929) among European nations
- **Many smaller nations** reported 0 recoveries — likely a data collection gap rather than actual outcome
- **Mainland China (Hubei)** had 63,616 recoveries out of 68,128 confirmed — a 93% recovery rate

---

## Data cleaning & feature engineering

- Removed records where confirmed cases = 0 (17 countries with no data)
- Created derived column: `Mortality_Rate = (Deaths / Confirmed) × 100`
- Grouped US states separately from country-level records for accurate country comparison
- Handled NaN values in the `State` column (most countries have no state-level breakdown)

---

## Project structure

```
covid19-global-analysis/
│
├── Covid-19_analysis.ipynb       # Main analysis notebook
├── covid_19_data.csv             # Dataset (source: Kaggle)
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

## How to run

1. Clone this repository
   ```bash
   git clone https://github.com/ManasDhotre/covid19-global-analysis.git
   cd covid19-global-analysis
   ```

2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter and open the notebook
   ```bash
   jupyter notebook Covid-19_analysis.ipynb
   ```

---

## Author

**Manas Dhotre**
Aspiring Data Scientist | Python · Pandas · Data Analysis
📍 Pune, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/manas-dhotre/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/ManasDhotre)

---

## Acknowledgements

Dataset sourced from [Kaggle – Covid-19 Dataset](https://www.kaggle.com/datasets/imdevskp/corona-virus-report)

> Note: This dataset is a point-in-time snapshot from April 29, 2020 — early in the pandemic. Numbers have changed significantly since.
