### Data Acquisition
Run the first cell of the notebook to fetch live regional data via `yfinance`.
* `ZAR=X` (South Africa)
* `ZMW=X` (Zambia)
* `MZN=X` (Mozambique)

### Running the Simulation
Ensure you have run the ZiG reconstruction cell first. The Monte Carlo engine requires both `regional_forex_data.csv` and `zimbabwe_zig_data.csv` to be present in the directory.

### Key Variables
* `MC_SIMS`: Number of iterations (Default: 5000).
* `zig_revenue_ratio`: The percentage of rental income collected in local currency (Default: 40%).