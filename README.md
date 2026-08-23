# Cross-Sectional Equity Signal Analysis: Reversal vs. Momentum

## Overview

This project investigates whether **short-horizon reversal** or **medium-horizon momentum** produces stronger cross-sectional performance within a 30-stock U.S. equity universe.

Using historical price data from 2020 through 2024, the analysis constructs weekly long-short portfolios based on cross-sectional signal rankings and compares multiple lookback specifications.

The project focuses on four signals:

* 3-week reversal
* 5-week reversal
* 8-week reversal
* 12-week momentum

Among the tested specifications, the **12-week momentum signal produced the strongest risk-adjusted performance**, with a Sharpe ratio of approximately **0.73**.

## Research Question

> Do short-horizon reversal signals or medium-horizon momentum signals generate stronger cross-sectional returns in a weekly long-short equity framework?

## Data

* **Source:** Yahoo Finance via `yfinance`
* **Period:** January 2020 – December 2024
* **Universe:** 30 U.S. equities
* **Input:** Adjusted closing prices
* **Frequency:** Daily prices resampled to weekly Friday observations

The stock universe includes:

`AAPL`, `MSFT`, `GOOGL`, `AMZN`, `META`, `NVDA`, `TSLA`, `NFLX`, `AMD`, `INTC`,
`CSCO`, `ORCL`, `IBM`, `ADBE`, `CRM`, `QCOM`, `TXN`, `AVGO`, `AMAT`, `MU`,
`JPM`, `GS`, `MS`, `BAC`, `WFC`, `XOM`, `CVX`, `JNJ`, `PG`, `KO`.

## Methodology

### 1. Signal Construction

For reversal strategies, the signal is defined as the negative trailing return:

```text
Reversal Signal = - Past N-Week Return
```

Three reversal horizons are tested:

* 3 weeks
* 5 weeks
* 8 weeks

The momentum specification uses the trailing 12-week return directly:

```text
Momentum Signal = Past 12-Week Return
```

### 2. Cross-Sectional Ranking

At each weekly observation:

1. Stocks are ranked by signal value.
2. The **top 20%** of the universe is assigned to the long portfolio.
3. The **bottom 20%** is assigned to the short portfolio.
4. Stocks within each side are equally weighted.

With 30 stocks, the portfolio therefore holds approximately six long and six short positions at each rebalance.

### 3. Forward Return Evaluation

Portfolio positions formed using information available at week (t) are evaluated using returns during the following week.

The weekly long-short return is:

```text
Long-Short Return = Mean(Long Portfolio Return) - Mean(Short Portfolio Return)
```

This structure avoids using the same-period return both to construct the signal and evaluate its subsequent performance.

### 4. Performance Metrics

Each signal is evaluated using:

* Annualized mean return
* Annualized volatility
* Sharpe ratio
* Maximum drawdown
* Cumulative return

Annualization assumes 52 weekly periods per year. The Sharpe ratio in the current implementation assumes a zero risk-free rate.

## Results

| Strategy         | Annualized Return | Annualized Volatility | Sharpe Ratio | Max Drawdown |
| ---------------- | ----------------: | --------------------: | -----------: | -----------: |
| 3W Reversal      |            -7.06% |                25.41% |        -0.28 |      -60.13% |
| 5W Reversal      |             4.28% |                24.59% |         0.17 |      -32.48% |
| 8W Reversal      |            -2.56% |                27.88% |        -0.09 |      -54.28% |
| **12W Momentum** |        **22.05%** |            **30.21%** |     **0.73** |  **-26.04%** |

## Key Findings

The reversal specifications produced weak and inconsistent results across the tested horizons. The 3-week and 8-week reversal strategies generated negative annualized returns, while the 5-week specification produced only modest positive performance.

In contrast, **12-week momentum clearly outperformed the tested reversal signals**, producing the highest annualized return and Sharpe ratio as well as a smaller maximum drawdown than the 3-week and 8-week reversal strategies.

These results suggest that, within this particular universe and sample period, medium-horizon continuation was substantially stronger than short-horizon mean reversion.

## Project Development

The notebook documents the research process from an initial small-universe reversal prototype to the final 30-stock weekly comparison framework.

The workflow includes:

1. Market data ingestion and validation
2. Return and signal construction
3. Initial reversal strategy testing
4. Expansion from a small prototype universe to 30 equities
5. Quantile-based portfolio construction
6. Weekly strategy implementation
7. Reusable backtesting function development
8. Multi-horizon reversal and momentum comparison
9. Performance and drawdown visualization

## Tech Stack

* **Python**
* **pandas**
* **NumPy**
* **yfinance**
* **matplotlib**
* **Jupyter Notebook**

## Project Structure

```text
cross-sectional-equity-signals/
│
├── README.md
├── cross_sectional_signal_analysis.ipynb
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository and install the required packages:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook cross_sectional_signal_analysis.ipynb
```

A minimal `requirements.txt` for the current implementation is:

```text
pandas
numpy
yfinance
matplotlib
```

## Limitations

This project is intended as an exploratory quantitative research exercise rather than a production trading strategy.

Important limitations include:

* The equity universe is manually selected and fixed across the historical sample.
* Transaction costs, bid-ask spreads, slippage, and market impact are not modeled.
* Portfolio turnover is not explicitly penalized.
* The analysis tests a limited set of lookback horizons rather than performing a comprehensive parameter search.
* Results are specific to the selected universe and the 2020–2024 sample period.
* The manually selected universe may introduce selection or survivorship-related bias.

Future extensions could include a broader and historically point-in-time universe, transaction-cost modeling, turnover analysis, additional signal horizons, and more robust validation across different market regimes.

## Author

**Siying (Scarlett) Song**
M.S. in Mathematics, New York University
