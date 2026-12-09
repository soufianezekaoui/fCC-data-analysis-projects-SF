# Mean-Variance-Standard Deviation Calculator

**freeCodeCamp — Data Analysis with Python Certification | Project 1 of 5**

A Python-based statistical calculator that uses NumPy to compute descriptive statistical measures across the rows, columns, and flattened representation of a 3 × 3 matrix.

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Array_Computing-green.svg)](https://numpy.org/)

---

## 1. Project Overview

This project introduces fundamental numerical computing and statistical operations using Python and NumPy.

The `calculate()` function accepts a list containing exactly nine numerical elements, transforms it into a 3 × 3 matrix, and computes six statistical measures across three different dimensions:

- Mean
- Variance
- Standard deviation
- Maximum
- Minimum
- Sum

The results are returned in a structured Python dictionary.

## 2. Methodology

The implementation follows three main steps:

**1. Input Validation and Transformation**

The function verifies that the input contains exactly nine elements before converting it into a NumPy array with a 3 × 3 shape.

**2. Statistical Computation**

Each statistical measure is calculated along three dimensions:

| Dimension | NumPy Axis | Description |
|---|---|---|
| Columns | `axis=0` | Computes statistics vertically |
| Rows | `axis=1` | Computes statistics horizontally |
| Flattened | `None` | Computes statistics across all nine elements |

**3. Result Formatting**

The calculated values are organized into a dictionary, with each statistical measure containing three corresponding results: column-wise, row-wise, and overall.

## 3. Usage

**Import the function**

```python
from mean_var_std import calculate
```

**Example: Statistical calculation**

```python
result = calculate([0, 1, 2, 3, 4, 5, 6, 7, 8])

print(result)
```

**Expected output**

```python
{
    'mean': [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
    'variance': [[6.0, 6.0, 6.0],
                 [0.66666667, 0.66666667, 0.66666667],
                 6.66666667],
    'standard deviation': [[2.44948974, 2.44948974, 2.44948974],
                           [0.81649658, 0.81649658, 0.81649658],
                           2.5819889],
    'max': [[6, 7, 8], [2, 5, 8], 8],
    'min': [[0, 1, 2], [0, 3, 6], 0],
    'sum': [[9, 12, 15], [3, 12, 21], 36]
}
```

**Input validation**

The function raises a `ValueError` when the input does not contain exactly nine elements.

```python
calculate([1, 2, 3])
```

## 4. Installation & Execution

**Requirements**

- Python 3.7 or higher
- NumPy

**Clone the repository**

```bash
git clone https://github.com/soufianezekaoui/mean-var-std-calculator.git

cd mean-var-std-calculator
```

**Install the dependency**

```bash
pip install numpy
```

**Run the project**

```bash
python main.py
```

**Execute the tests**

```bash
python -m pytest test_module.py
```

## 5. Project Structure

```text
mean-var-std-calculator/
├── mean_var_std.py
├── main.py
├── test_module.py
└── README.md
```

## 6. Concepts & Learning Outcomes

This project reinforces several fundamental concepts in numerical computing and data analysis:

- **NumPy arrays:** Creating and reshaping multidimensional arrays.
- **Axis-based operations:** Understanding dimensional computations using `axis=0`, `axis=1`, and `axis=None`.
- **Descriptive statistics:** Computing mean, variance, standard deviation, minimum, maximum, and sum.
- **Input validation:** Handling invalid inputs through exception handling.
- **Data representation:** Converting numerical results into structured Python data types.

## 7. References

- **Project Specification:** [freeCodeCamp — Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/)
- **NumPy Documentation:** [NumPy Official Documentation](https://numpy.org/doc/)

---

## Author

**SOUFIANE ZEKAOUI**

- **GitHub:** [soufianezekaoui](https://github.com/soufianezekaoui)
- **freeCodeCamp:** [My Profile](https://www.freecodecamp.org/soufzeka19371020)

---

*Part of the freeCodeCamp Data Analysis with Python Certification curriculum.*