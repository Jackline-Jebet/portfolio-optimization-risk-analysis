# Portfolio Optimization & Risk Analysis

**MSc Financial Engineering | Portfolio Management**

A quantitative portfolio management project investigating how portfolio construction affects **return, risk, diversification, concentration, and out-of-sample performance**.

The analysis uses 10 large US equities and compares unconstrained Mean-Variance Optimization with an **18% maximum position constraint**, followed by out-of-sample testing, Fama-French five-factor analysis, efficient-frontier analysis, and Monte Carlo simulation.

---

## Project Objective

The central research question is:

> **How does portfolio construction change when we control concentration, and does the resulting portfolio perform differently on unseen data?**

The project examines whether limiting individual portfolio positions can reduce excessive concentration and produce a more robust allocation when evaluated outside the estimation period.

---

## Dataset

The portfolio consists of 10 large US equities:

| Ticker | Company         |
| ------ | --------------- |
| TSLA   | Tesla           |
| WMT    | Walmart         |
| BAC    | Bank of America |
| GS     | Goldman Sachs   |
| LLY    | Eli Lilly       |
| MRK    | Merck           |
| GOOG   | Alphabet        |
| META   | Meta            |
| AAPL   | Apple           |
| XOM    | Exxon Mobil     |

Daily adjusted closing prices are used to calculate daily returns.

### Time Periods

**Estimation period:** September 2023 – September 2025

**Out-of-sample period:** October – December 2025

The out-of-sample period is kept separate from portfolio construction to evaluate performance on data that was not used during optimization.

---

## Methodology

### 1. Asset Analysis

Before portfolio construction, the project examines:

* Annualized expected returns
* Annualized volatility
* Return-to-volatility ratios
* Covariance
* Correlation between assets

A correlation heatmap is also generated to examine diversification relationships across the equity universe.

---

### 2. Mean-Variance Optimization

The portfolio objective is to identify the **maximum-Sharpe portfolio** using expected returns and the annualized covariance matrix.

Two portfolio specifications are compared:

**Step 1 — Unconstrained**

* Long-only
* Fully invested
* No individual position cap

**Step 2 — 18% Position Cap**

* Long-only
* Fully invested
* Maximum 18% allocation to any individual stock

This comparison demonstrates how concentration constraints affect the optimal portfolio.

---

### 3. Efficient Frontier

Efficient frontiers are constructed under both portfolio specifications.

The analysis compares the feasible risk-return trade-off with and without the 18% position constraint and identifies the corresponding maximum-Sharpe portfolios.

---

### 4. Out-of-Sample Backtest

The optimized portfolios are evaluated during **October–December 2025**, a period excluded from portfolio construction.

The portfolios are held at fixed weights without rebalancing.

Performance is evaluated using:

* Cumulative return
* Annualized volatility
* Sharpe ratio
* Maximum drawdown

Return attribution is also calculated to identify how individual assets contributed to portfolio performance.

> **Important:** The out-of-sample period is relatively short. The results should therefore be interpreted as an empirical test of the portfolios rather than evidence of persistent investment skill.

---

### 5. Model Validation

The notebook includes validation checks covering:

* Estimation and test-period separation
* Missing price observations
* Portfolio weight sums
* Long-only constraints
* Position-cap compliance
* Covariance matrix positive definiteness
* Portfolio and frontier consistency

The analysis stops if any of the required validation checks fail.

---

### 6. Fama-French Five-Factor Analysis

The 18%-cap portfolio is evaluated using the Fama-French five-factor framework:

* **Mkt-RF** — Market
* **SMB** — Size
* **HML** — Value
* **RMW** — Profitability
* **CMA** — Investment

The analysis uses a **chronological training/test split** rather than randomly shuffling the time series, avoiding look-ahead bias.

The model includes:

* Ordinary Least Squares (OLS)
* HAC-robust inference
* Huber robust regression
* Residual diagnostics
* Out-of-sample R² and RMSE
* Coefficient stability analysis
* Rolling market-beta analysis

---

### 7. Monte Carlo Simulation

Monte Carlo simulation is used to investigate how quickly randomly generated portfolios approach the exact optimization solution.

The simulation is performed using five selected assets:

* AAPL
* BAC
* LLY
* WMT
* XOM

Two cases are examined:

* **No position cap**
* **30% maximum position cap**

The analysis evaluates:

* Sharpe-ratio convergence
* Distance between simulated and optimized weights
* Maximum weight error
* Acceptance rate under constrained random sampling
* Number of simulations required to approach the optimized solution

The purpose of the simulation is not to replace mathematical optimization, but to demonstrate the efficiency and limitations of random portfolio search.

---

## Key Findings

### Portfolio Concentration

The unconstrained maximum-Sharpe portfolio tends to become highly concentrated in a small number of assets.

Introducing an **18% position limit** forces the optimizer to distribute capital across a broader set of securities.

### Out-of-Sample Performance

The constrained portfolio is evaluated against the unconstrained portfolio during the October–December 2025 test period.

The comparison focuses on whether reducing concentration affected:

* Return
* Volatility
* Sharpe ratio
* Drawdown

Because the test period is short, the results should not be interpreted as a prediction of future performance.

### Risk Exposure

The Fama-French analysis examines the portfolio's exposure to market, size, value, profitability, and investment factors.

The project also evaluates whether factor exposures remain stable between the training and test periods.

### Monte Carlo Efficiency

The simulation demonstrates that random portfolio generation can identify increasingly good portfolios as the number of simulations increases.

However, position constraints reduce the proportion of randomly generated portfolios that are feasible, making constrained random search substantially less efficient.

---

## Overall Conclusion

The project demonstrates that portfolio optimization is sensitive to both **estimation uncertainty and concentration constraints**.

An unconstrained optimizer can produce extreme allocations when historical estimates strongly favor a small number of securities. Introducing a practical position limit changes the feasible investment set and can lead to a more diversified portfolio.

The out-of-sample analysis highlights the importance of testing portfolio decisions on unseen data, while the factor analysis provides additional insight into the sources of portfolio risk.

Finally, the Monte Carlo experiments show why simulation is useful for understanding the optimization landscape, while mathematical optimization remains more efficient for identifying the exact portfolio solution.

---

## Tools & Technologies

### Programming

* Python
* NumPy
* Pandas
* SciPy
* Matplotlib
* Statsmodels
* yfinance

### Quantitative Finance

* Mean-Variance Optimization
* Maximum-Sharpe Portfolio
* Efficient Frontier
* Portfolio Risk Analysis
* Out-of-Sample Backtesting
* Fama-French Five-Factor Model
* Monte Carlo Simulation
* Portfolio Return Attribution

---

## Repository Structure

```text
portfolio-optimization-risk-analysis/
│
├── README.md
└── portfolio_management_github.ipynb
```

The notebook contains the complete analysis, calculations, visualizations, validation checks, and results.

---

## Academic Context

This project was completed as part of the **MSc Financial Engineering — Portfolio Management** course at **WorldQuant University**.

It applies quantitative portfolio-management techniques to real market data and emphasizes the importance of:

* Risk-adjusted portfolio construction
* Diversification
* Concentration control
* Out-of-sample validation
* Factor-based risk analysis
* Computational efficiency
