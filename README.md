# Asset-Liability Management (ALM) Solvency Simulator

A Monte Carlo asset-liability simulation evaluating the 10-year solvency of a $10M portfolio against compounding liability obligations. This project models asset returns using Geometric Brownian Motion (GBM) and stress-tests portfolio asset allocations (Baseline vs. Aggressive) while accounting for policyholder lapses and surrender charges.

## Project Overview
In insurance and actuarial science, managing the mismatch between asset growth and liability guarantees is critical. This interactive Python tool simulates 1,000 scenarios over a 10-year horizon to quantify solvency risks, evaluating:
* **Baseline Strategy (70/30 Bonds/Equity):** Lower volatility but higher initial probability of shortfall.
* **Aggressive Strategy (10/90 Bonds/Equity):** High average surplus but extreme tail risk (VaR/CTE).

## Key Actuarial Findings
* **The Compounding Liability Trap:** Accounting for the ~4.14% compounding liability growth rate revealed a **10.4% baseline probability of insolvency**, which was completely masked when analyzing flat liabilities.
* **Aggressive Asset Allocation Mismatch:** Shifting to a 90% equity split nearly doubles average surplus but introduces massive tail risk. The **95% Conditional Value at Risk (CTE) jumps to a -$5.47M shortfall**, threatening more than half of the initial asset pool.
* **Product Design Recommendations:** Proposed structural features to mitigate risk, including **Discretionary Interest Crediting** and **Dynamic Surrender Charges** linked to market performance.

## Tech Stack & Methodology
* **Language:** Python 3
* **Libraries:** `numpy` (multivariate path generation), `pandas` (data structures), `plotly` (interactive visualizations)
* **Mathematical Modeling:** Geometric Brownian Motion (GBM) for equity returns; iterative annual liability/asset rebalancing loops including lapse payouts.
