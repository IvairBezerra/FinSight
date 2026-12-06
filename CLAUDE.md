# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

FinSight ("Previsão de Preço de Ativos") is a course project (DSA – Engenharia Financeira com IA) for predicting financial asset prices from Yahoo Finance data. The whole project currently lives in one Jupyter notebook, `FinSight.ipynb`. There is no package, no test suite, no linter config and no build step.

## Environment and commands

`requirements.txt` needs **Python ≥ 3.11**: it pins `numpy==2.3.0` and `ipython==9.3.0`, and neither installs on 3.10. Create a 3.11+ environment first (`.venv/` is gitignored):

```bash
python3.11 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab FinSight.ipynb
# headless run of every cell; writes a copy and leaves the source notebook untouched
.venv/bin/jupyter nbconvert --to notebook --execute FinSight.ipynb --output <some-dir>/FinSight.out.ipynb
```

- The notebook downloads live data from Yahoo Finance. Running it needs network access, and the numbers change between runs.
- The first two code cells run `%pip install -q -U watermark` and `%pip install -q yfinance`, with no version pins. Running them installs into whatever kernel is active and can move it off the versions in `requirements.txt`.
- The saved outputs are not from the pinned versions. The `%watermark` cell shows they came from Python 3.11.9 with yfinance 0.2.57, scikit-learn 1.6.0, pandas 2.2.3 and numpy 2.1.1. Expect small output differences when you re-run.

## Notebook workflow

Run the cells in order. Later cells mutate `df_hist` in place (`del df_hist['Dividends']`), so running a cell again raises a `KeyError`.

1. Setup: the installs, the imports, and `%watermark --iversions`. The imports cell also calls `warnings.filterwarnings('ignore')` for the whole session.
2. Extraction: `yf.Ticker("^GSPC").history(period="max")` → `df_hist`. Change the ticker string to analyse another instrument.
3. EDA: shape/head/tail/describe, a matplotlib line plot of `Close`, then the `Dividends` and `Stock Splits` columns are dropped, leaving `Open/High/Low/Close/Volume`.
4. Modeling (planned, not yet written): the imports already set up `StandardScaler` → `train_test_split` → `LinearRegression`, evaluated with `sklearn.metrics`. Standardize features before training.

## Data gotchas for modeling

- `df_hist.index` is a timezone-aware `DatetimeIndex` (America/New_York). Normalize it or localize consistently before joining with other data sources.
- The history starts on 1927-12-30. The earliest rows have `Volume == 0` and `Open == High == Low == Close`, so OHLC or volume features carry no information there. Trim the date range or filter those rows before training.
- This is a time series. A default shuffled `train_test_split` leaks future data into training, so split chronologically (e.g. `shuffle=False`).

## Conventions

- Markdown headings and code comments are in Portuguese. Keep new cells in the same style.
- `.github/copilot-instructions.md` holds the earlier AI-agent guidance for this repo. Keep it consistent with this file when the workflow changes.
