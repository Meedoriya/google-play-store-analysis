# Google Play Store Apps: Exploratory Analysis

Cleaning and exploratory analysis of about 10.8k Google Play app listings with pandas:
duplicates, text-typed numbers, outliers in prices, and the categories that dominate installs.

The full analysis is in [`notebooks/google_play_store_analysis.ipynb`](notebooks/google_play_store_analysis.ipynb).

## Key findings

- **The raw data needs cleaning first.** About 11% of rows are duplicate listings of the same app,
  and price and installs are stored as text (`'$4.99'`, `'10,000+'`).
- **The market is mostly free.** 92% of apps are free.
- **Average prices are misleading.** FINANCE looks like the most expensive paid category
  (mean $171), but its median is $29: the mean is driven by $399.99 "I am rich" novelty apps.
- **Installs are concentrated.** Five of 33 categories (GAME, COMMUNICATION, TOOLS, PRODUCTIVITY,
  SOCIAL) hold 59% of all installs; games alone have at least 13.9 billion.

## Project structure

```
.
├── data/          # raw data, not tracked by git
├── notebooks/     # analysis notebook
├── outputs/       # files written by the notebook, not tracked by git
└── pyproject.toml
```

## How to run

1. Install [uv](https://docs.astral.sh/uv/) and the dependencies:

   ```bash
   uv sync
   ```

2. Download `googleplaystore.csv` from
   [Kaggle: Google Play Store Apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
   and put it into `data/`.

3. Start Jupyter and open the notebook:

   ```bash
   uv run jupyter lab
   ```

The notebook was run on the copy of the dataset distributed with the karpov.courses
ML Engineer course, which has one malformed row removed. The cleaning step handles the
original Kaggle file as well.

## Tools

Python 3.12, pandas, matplotlib, Jupyter, uv.
