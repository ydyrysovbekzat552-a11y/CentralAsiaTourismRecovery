# Central Asia Tourism Recovery Analysis (2000–2024)

## Project Overview

This project analyzes how the tourism sector in Central Asia recovered from the COVID-19 pandemic using international tourist arrivals data.

The study focuses on:

- Kazakhstan
- Kyrgyz Republic
- Uzbekistan
- Tajikistan
- Mongolia

A Tourism Recovery Index was created to compare each country's recovery relative to its pre-pandemic tourism level in 2019.

---

## Research Question

**Which Central Asian countries recovered the fastest from the COVID-19 tourism collapse?**

The project examines:

- Long-term tourism trends (2000–2024)
- Impact of COVID-19 on tourist arrivals
- Recovery speed after the pandemic
- Countries that exceeded their pre-pandemic tourism levels

---

## Data Sources

### World Bank Open Data API

Indicator:

- International tourism, number of arrivals (`ST.INT.ARVL`)

### Additional Sources

Missing observations for 2021–2024 were supplemented manually using official tourism statistics and public tourism reports.

---

## Methodology

### 1. Data Collection

Tourism arrivals data were collected for five countries between 2000 and 2024.

### 2. Data Cleaning

- Converted dates to datetime format
- Removed duplicate observations
- Filled missing post-pandemic observations using manually collected statistics
- Standardized country names

### 3. Recovery Index

A Tourism Recovery Index was constructed:

$
Recovery\ Index = \frac{Tourists\ in\ Year}{Tourists\ in\ 2019} \times 100
$

Interpretation:

- 100 = fully recovered to 2019 level
- Below 100 = not yet recovered
- Above 100 = exceeded pre-pandemic tourism levels

### 4. Visualization

Line charts were created to compare:

![Tourist arrivals over time](figures/tourist_arrivals.png)
![Tourism Recovery Index across countries](figures/tourism_recovery_index.png)

---

## Key Findings

### Recovery Ranking (2024)

| Country | Recovery Index |
|----------|----------:|
| Kazakhstan | 179.7 |
| Uzbekistan | 121.5 |
| Mongolia | 114.6 |
| Tajikistan | 107.7 |
| Kyrgyz Republic | 101.4 |

### Main Results

- Kazakhstan experienced the strongest recovery, reaching almost **180%** of its 2019 tourism level.
- Uzbekistan exceeded its pre-pandemic tourism level by more than **20%**.
- Mongolia and Tajikistan also surpassed their 2019 benchmarks.
- Kyrgyz Republic recovered more slowly but returned to approximately its pre-pandemic level by 2024.
- All countries experienced a dramatic decline in 2020 due to COVID-19 restrictions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib

---

## Project Structure

```text
CentralAsiaTourismRecovery/
│
├── inflation_tracker.ipynb
├── inflation_data.csv
├── inflation_chart.png
├── cpi_index_chart.png
├── summary_stats.csv
└── README.md
```