# Data Profiler — Pandav

A notebook that profiles any CSV file using only pandas, numpy and matplotlib.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook profiler.ipynb
```

Then use **Kernel → Restart & Run All**. To profile another file, change `CSV_PATH` in the first code cell.

## Features

- [x] F1 Overview
- [x] F2 Missing values
- [x] F3 Numeric statistics
- [x] F4 Histograms
- [x] F5 Categorical summary
- [x] F6 Alerts
- [ ] F7 Key findings
