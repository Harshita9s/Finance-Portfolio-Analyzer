# Automated Portfolio Risk & Return Analyzer

An analytical financial tool that pulls live market infrastructure data via the Yahoo Finance API to evaluate and plot risk-return profiles using the Sharpe Ratio framework.

## 🛠️ Tech Stack & Concepts
* **Language:** Python (Google Colab Environment)
* **Libraries:** `yfinance`, `pandas`, `matplotlib`
* **Core Metrics:** Annualized Performance, Standard Deviation (Risk/Volatility), Risk-Adjusted Return (Sharpe Ratio with a 4% risk-free benchmark)

## 📊 Key Findings & Strategic Analysis
Based on a 5-year historical window (2021–2026), this analyzer revealed:
* **JPMorgan (JPM):** Demonstrated the strongest asset efficiency with a **Sharpe Ratio of 0.84**, delivering the highest returns with lower relative volatility compared to major technology equities.
* **Gold (GLD):** Functioned perfectly as a defensive systemic hedge, logging the lowest volatility (~15.6%) and a strong risk-adjusted profile (**0.82**).
* **Tech Equities (AAPL & MSFT):** Exhibited higher underlying volatility without yielding proportional risk premiums, resulting in lower Sharpe Ratios.

## 📉 Visual Asset Allocation Profile
Below is the risk vs. return scatter plot generated automatically by the pipeline:

![Portfolio Risk vs Return Chart](risk_return_chart.png)

---
*Developed as a baseline quantitative project to explore financial data engineering and system-level market constraints.*
