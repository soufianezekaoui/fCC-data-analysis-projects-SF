# Sea Level Predictor

**freeCodeCamp — Data Analysis with Python Certification | Final Project (5/5)**

A statistical analysis of historical global sea level measurements (1880–2013), using linear regression to examine long-term trends and explore potential sea level projections through 2050.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![SciPy](https://img.shields.io/badge/SciPy-Statistical_Analysis-orange.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

---

## 1. Project Overview

This project investigates historical sea level changes using the Environmental Protection Agency (EPA) dataset provided by freeCodeCamp.

The analysis applies linear regression to historical measurements to:

- Examine long-term sea level trends.
- Estimate the rate of sea level rise.
- Compare historical and more recent trends.
- Generate statistical projections through 2050.
- Investigate potential changes in the rate of sea level rise.

## 2. Methodology

The analysis employs two linear regression models:

**Model 1 — Historical Trend (1880–2013)**

Uses the complete historical dataset to estimate the long-term relationship between time and sea level measurements.

**Model 2 — Recent Trend (2000–2013)**

Uses observations from 2000 onward to examine the more recent rate of sea level change.

Both models are extrapolated to 2050, allowing a comparison between long-term historical behavior and the more recent observed trend.

*These projections are statistical extrapolations based on historical data, not definitive forecasts of future sea levels.*

## 3. Visualizations

### Required Visualization

**Historical Sea Level Measurements and Regression Models**

![Sea Level Plot](data/files/sea_level_plot.png)

The visualization presents:

- **Blue markers:** Historical sea level measurements (1880–2013).
- **Red line:** Linear regression fitted to the complete dataset.
- **Green dashed line:** Linear regression fitted to observations from 2000 onward.
- **Star markers:** Estimated 2050 sea levels from both models.

The comparison illustrates how the estimated long-term rate differs from the rate observed during the more recent period.

### Additional Analysis

**2050 Prediction Comparison**

![Prediction Comparison](data/files/prediction_comparison.png)

A comparative visualization of the two regression models, highlighting differences in their estimated rates of change and projected sea levels by 2050.

## 4. Statistical Analysis

The implementation extends the required visualization with additional statistical calculations, including:

- Regression slopes and intercepts.
- Coefficients of determination (R²).
- Statistical significance (p-values).
- Standard errors of estimated slopes.
- Comparative sea level projections.
- Estimated years for reaching selected sea level milestones.

### Illustrative Results

| Statistical Measure | Historical Model | Recent Model |
|---|---:|---:|
| Observation period | 1880–2013 | 2000–2013 |
| Estimated slope (in/year) | 0.0630 | 0.1664 |
| R² | 0.9697 | 0.9531 |
| 2050 projection (inches) | 10.18 | 15.38 |

The recent-period model produces a steeper regression slope than the historical model, indicating a higher observed rate of sea level rise during the selected period.

**Interpretation:** The difference between the two projections illustrates the sensitivity of linear extrapolation to the historical period selected for model fitting. It should not be interpreted as proof that the recent rate will remain constant through 2050.

## 5. Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| SciPy | Linear regression and statistical analysis |

## 6. Execution

**Install dependencies**

```bash
pip install -r requirements.txt
```

**Run the complete analysis**

```bash
python sea_level_predictor.py
```

**Run the freeCodeCamp test suite**

```bash
python main.py
```

The execution generates the required visualization and the additional prediction comparison chart inside `data/files/`.

## 7. Project Structure

```text
sea-level-predictor/
├── data/
│   ├── files/
│   │   ├── prediction_comparison.png
│   │   └── sea_level_plot.png
│   └── epa-sea-level.csv
├── .gitignore
├── LICENSE
├── README.md
├── main.py
├── requirements.txt
├── sea_level_predictor.py
└── test_module.py
```

## 8. References

- **Project Specification:** [freeCodeCamp — Sea Level Predictor](https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/sea-level-predictor)
- **Dataset:** [freeCodeCamp — Sea Level Predictor Repository](https://github.com/freeCodeCamp/boilerplate-sea-level-predictor)

---

## Author

**Soufiane ZEKAOUI**

- **GitHub:** [soufianezekaoui](https://github.com/soufianezekaoui)
- **LinkedIn:** [Soufiane Zekaoui](https://linkedin.com/in/soufiane-zekaoui-445b1b352/)
- **Portfolio:** [Personal Website](https://soufianezekaoui.github.io/my_soufianeze_portfolio/)

---

*Final project of the freeCodeCamp Data Analysis with Python Certification curriculum.*