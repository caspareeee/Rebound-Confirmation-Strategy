# After Stock and ETF Selloffs: Buy at Slowdown or Wait for Rebound Confirmation?

This project compares two entry timings using historical SPY data and validates the same rules on the IWM small-cap ETF.

[Open the executed Jupyter Notebook](orie5258_project.ipynb)

## Installation and Execution

1. Keep the entire project folder, including `data`.
2. Open the Notebook in VS Code or Jupyter and select a Python kernel. The project was validated with Python 3.13.
3. Run the following in a Notebook code cell to install dependencies:

```python
%pip install -r requirements.txt
```

4. Restart the kernel, then run all cells from the beginning. Set the working directory to the project folder containing the Notebook.

Saved tables and figures can be viewed without rerunning. After installing dependencies, the included data support offline execution.

## Data Files

| File | Purpose |
|---|---|
| `data/spy_yahoo_raw.json` | Raw Yahoo Finance SPY snapshot for the main backtest. |
| `data/iwm_yahoo_raw.json` | Raw Yahoo Finance IWM snapshot for validation in Section 5.4. |
| `data/nyse_trading_days.csv` | NYSE trading calendar used to detect missing sessions. Generated using the NYSE calendar in pandas-market-calendars 4.6.1. |
| `data/spy_daily.csv` | Cleaned SPY daily prices, regenerated when the Notebook runs. |

Prices cover 2008–2025. Use 2010–2018 for development and validation, and 2019–2025 for the formal test.
