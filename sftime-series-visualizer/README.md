# Time Series Visualizer

**freeCodeCamp — Data Analysis with Python Certification | Project 4 of 5**

A time-series analysis of freeCodeCamp forum page views, examining daily traffic evolution, temporal patterns, and seasonal variations from May 2016 to December 2019.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-green.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange.svg)

---

## 1. Project Overview

This project investigates approximately 3.5 years of daily page-view data from the freeCodeCamp forum. Using Python's data analysis and visualization libraries, it explores the temporal characteristics of website traffic and identifies patterns across different time scales.

The analysis focuses on:

- Long-term traffic evolution and growth.
- Monthly and yearly variations.
- Seasonal patterns and distribution.
- Differences in activity between weekdays and weekends.
- Identification of peak and low-traffic periods.

## 2. Visualizations

The project implements the three visualizations required by freeCodeCamp, complemented by two additional analyses.

### Required Visualizations

**1. Daily Page Views — Line Plot**

![Daily Page Views](line_plot.png)

Illustrates the evolution of daily page views over the observation period, highlighting long-term trends and fluctuations.

**2. Monthly Average Page Views — Bar Chart**

![Monthly Average Page Views](bar_plot.png)

Compares average monthly page views across different years to examine temporal growth and seasonal variations.

**3. Temporal Distribution — Box Plots**

![Temporal Distribution](box_plot.png)

Examines the distribution of page views through two perspectives:
- Year-wise distribution: annual changes in traffic levels and variability.
- Month-wise distribution: seasonal differences throughout the calendar year.

### Additional Visualizations

**4. Weekly Traffic Distribution**

![Weekly Traffic Distribution](weekday_pattern.png)

Compares average traffic across the seven days of the week to identify differences in user activity.

**5. Monthly Traffic Heatmap**

![Monthly Traffic Heatmap](monthly_heatmap.png)

Presents average monthly page views across years, facilitating the identification of seasonal patterns and periods of accelerated growth.

## 3. Statistical Analysis

Beyond graphical exploration, the analysis produces quantitative summaries, including:

- Annual average page views and year-over-year growth rates.
- Highest-traffic days.
- Weekday versus weekend comparisons.
- Overall descriptive statistics.
- Identification of the busiest and quietest months.

### Main Observations

The analysis highlights an overall upward trajectory in forum traffic between 2016 and 2019, alongside variations in monthly and weekly activity.

The annual comparisons suggest that traffic growth was particularly pronounced during the earlier observation period, while the monthly and weekly analyses provide additional insight into recurring temporal patterns.

*Note: Quantitative findings are derived from the cleaned dataset and should be interpreted in the context of the observation period.*

## 4. Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Statistical visualization |
| Seaborn | Advanced visualization |

## 5. Execution

**Install dependencies**

```bash
pip install -r requirements.txt
```

**Run the analysis**

```bash
python time_series_visualizer.py
```

**Run the freeCodeCamp test suite**

```bash
python main.py
```

## 6. Project Structure

```text
time-series-visualizer/
├── data/
│   └── fcc-forum-pageviews.csv
├── bar_plot.png
├── box_plot.png
├── line_plot.png
├── monthly_heatmap.png
├── weekday_pattern.png
├── main.py
├── test_module.py
├── time_series_visualizer.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 7. Author

**Soufiane ZEKAOUI**

- **GitHub:** [soufianezekaoui](https://github.com/soufianezekaoui)
- **LinkedIn:** [Soufiane Zekaoui](https://linkedin.com/in/soufiane-zekaoui-445b1b352/)
- **Portfolio:** [Personal Website](https://soufianezekaoui.github.io/my_soufianeze_portfolio/)

---

*Part of the freeCodeCamp Data Analysis with Python Certification curriculum.*