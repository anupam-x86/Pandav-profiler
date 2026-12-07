# Data Profiler

A Python-based data profiling project that explores CSV datasets and generates a structured report covering dataset characteristics, missing values, numerical statistics, categorical distributions and data-quality issues.

Built using **Python, Pandas, NumPy and Matplotlib** in a Jupyter Notebook.

## Overview

Before analysing a dataset or building a machine learning model, it is useful to understand the data first.

This project aims to automate that initial inspection by providing:

- Dataset dimensions and duplicate-row information.
- Numeric and categorical column identification.
- Missing-value counts and percentages.
- Descriptive statistics for numerical columns.
- Categorical summaries and value distributions.
- Visualisations for exploring columns.
- Data-quality alerts for common issues.

The profiler is designed to work with different CSV datasets without depending on predefined column names.

## Tech Stack

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
Data-Profiler/
│
├── profiler.ipynb
├── requirements.txt
├── README.md
├── .gitignore
│
└── data/
    └── titanic.csv
```

The `data/` and `tests/` directories are optional.

## Setup

Clone the repository:

```bash
git clone https://github.com/<username>/<repository-name>.git
cd <repository-name>
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Open `profiler.ipynb` in Jupyter Notebook.
2. Set the `CSV_PATH` variable to the location of your dataset.
3. Run the notebook using **Restart & Run All**.
4. Explore the generated tables, statistics, visualisations and alerts.

Example:

```python
CSV_PATH = "data/titanic.csv"
```

Change the path to profile another CSV file.

## Features

| Feature | Description | Status |
|---|---|---|
| Dataset overview | Rows, columns, duplicates and column types | Implemented |
| Missing values | Missing counts and percentages | Implemented |
| Numeric statistics | Mean, median, standard deviation, min, max and quartiles | Implemented |
| Histograms | Numerical column distributions | In progress |
| Categorical summary | Unique values, top value and frequency | Implemented |
| Categorical plots | Bar charts of frequent values | Pending |
| Data-quality alerts | Constant columns, missing values, duplicates and high cardinality | Implemented |
| Key findings | Dataset-specific observations | Pending |
| Structured summary | Machine-readable profiling results | In progress |

## Future Improvements

- Complete the automated summary dictionary.
- Generalise visualisations for arbitrary CSV columns.
- Add categorical distribution plots.
- Improve handling of edge cases.
- Add automated tests for profiling results.

---

*This project is a work in progress.*
