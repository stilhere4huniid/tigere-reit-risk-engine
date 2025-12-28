# Tigere REIT: Forex Risk & Strategic Hedging Engine 🇿🇼📈

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Sector](https://img.shields.io/badge/Sector-PropTech%20%2F%20FinTech-orange.svg)

## 📌 Executive Summary
This project is a Quantitative Finance suite designed to model the currency risk profile of **Tigere REIT**, Zimbabwe's first listed Real Estate Investment Trust. While Tigere's assets are USD-indexed, the local settlement environment (ZiG) introduces "Settlement Risk" and "Liquidity Gaps." 

This engine uses **Monte Carlo Simulations** and **Sensitivity Analysis** to determine the mathematical breakeven point where Zimbabwe’s high-yield premium is eroded by currency devaluation and conversion delays.

## 📊 Key Results & Visualizations
*(Note: Images located in `/assets/`)*

### 1. Reconstructed ZiG History
Reflects the official RBZ timeline from launch through the September 2024 devaluation.
![ZiG History](./assets/zig_history_verified.png)

### 2. Monte Carlo Risk Engine (2026 Forecast)
Simulates 5,000 potential paths for the ZiG currency over a 12-month horizon.
![Monte Carlo](./assets/zig_risk_simulation.png)

### 3. Regional Correlation Matrix
Identifies the "Natural Hedge" by analyzing ZAR, ZMW, and MZN movements.
![Correlation Matrix](./assets/correlation_matrix.png)

### 4. Yield Breakeven Analysis (The Alpha Trap)
Calculates exactly when the 8.5% Zim yield underperforms the 6.5% regional benchmark.
![Yield sensitivity](./assets/yield_sensitivity.png)

### 5. Liquidity Wall Stress Test
Quantifies the impact of 30-120 day USD conversion delays on net portfolio returns.
![Liquidity Wall](./assets/liquidity_wall.png)

---

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Data Sourcing:** `yfinance` (Real-time Market Data), RBZ Monetary Policy Reports.
* **Analytics:** `NumPy`, `Pandas`, `SciPy` (Monte Carlo Modeling).
* **Visualization:** `Matplotlib`, `Seaborn`.

---

## 🔍 Remaining Gaps & Limitations
While this model provides a robust stress test, the following gaps remain outside the scope of this simulation:

**Parallel Market Basis Risk:** The model utilizes official rates. Real-world construction and opex costs often track parallel market premiums, which may further squeeze margins.

**Absolute Liquidity Constraints:** We model the cost of waiting for USD, but not the risk of zero liquidity (total inability to convert capital).

Granular Lease Distribution: The model assumes a fixed 40% local currency collection ratio; actual performance varies based on tenant-specific USD/ZiG payment split.

Operational Agility (Treasury Velocity): We do not factor in the "Speed to Brick" strategy where cash is instantly deployed into construction materials to avoid overnight devaluation.

---

⚠️ Disclaimer
This repository is a Data Science portfolio piece demonstrating financial modeling techniques. It is an independent analysis and is not affiliated with Terrace Africa or Tigere REIT. The projections (Dec 2025 - Dec 2026) are based on simulated volatility and do not constitute investment advice. The creator assumes no liability for financial decisions made based on this model.

**Data Snapshot:** Market data as of Dec 28, 2025. Projections cover the FY2026 period.

---

⚖️ License
MIT License - Copyright (c) 2025 Adonis Chiruka

---

## 📂 Project Structure
```text
├── assets/
│   ├── zig_history_verified.png
│   ├── zig_risk_simulation.png
│   ├── correlation_matrix.png
│   ├── yield_sensitivity.png
│   └── liquidity_wall.png
├── data/
│   ├── regional_forex_data.csv
│   └── zimbabwe_zig_data.csv
├── Tigere_Risk_Analysis.ipynb  # Main Analysis Notebook
├── METHODOLOGY.md               # Technical breakdown of models
├── DOCUMENTATION.md             # Code documentation
├── requirements.txt             # Dependencies
├── .gitignore
├── LICENSE
└── README.md
```
---

## 📬 Contact
**Adonis Chiruka**
*Data Science & Financial Modeling*

* 📧 **Email:** stillhere4hunnid@gmail.com
* 🔗 **LinkedIn:** [Adonis Chiruka](https://www.linkedin.com/in/adonis-chiruka-70b265323)
* 🐙 **GitHub:** [stilhere4huniid](https://github.com/stilhere4huniid)