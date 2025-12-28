# Methodology: Technical Implementation

### 1. Data Reconstruction (ZiG)
As ZiG is not currently listed on global APIs (Yahoo Finance), a "Ground Truth" dataset was reconstructed using official Reserve Bank of Zimbabwe (RBZ) milestones:
* **April 2024:** Launch at 13.56.
* **Sept 2024:** Devaluation shock to 24.39.
* **Dec 2025:** Drift to ~26.03.
Linear interpolation with Gaussian noise was used to simulate Interbank volatility.

### 2. Monte Carlo Simulation
The risk engine uses a Geometric Brownian Motion (GBM) approach via Cholesky Decomposition. This ensures that simulated shocks to the ZiG respect the historical correlations with regional currencies (ZAR, ZMW, MZN).

### 3. Liquidity Risk Modeling
We applied a "Retention Loss" formula:
`Effective Yield = (Nominal Yield * % USD) + (Nominal Yield * % ZiG * (1 - Deval_Wait))`
This models the erosion of value while cash sits in a queue waiting for conversion.

### 🔍 Identified Gaps & Limitations
* **Parallel Market Premium:** The model primarily uses official rates. In reality, the "blended" cost of business may be higher due to parallel market spreads.
* **Forex Availability:** The model assumes liquidity exists at a price; it does not model "Zero-Liquidity" events where USD is entirely unavailable.
* **Treasury Agility:** The model does not factor in the "speed of reinvestment" where ZiG is instantly converted into construction materials (Hard Assets).