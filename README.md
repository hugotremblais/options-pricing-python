# Options pricing in Python

Monte Carlo pricing, delta hedging and the implied volatility surface of SPY.

- `01_monte_carlo.ipynb`: European, Asian and barrier options priced by simulation
- `02_delta_hedging.ipynb`: a short call hedged by rebalancing the delta
- `03_volatility_surface.ipynb`: implied volatility of SPY calls (bisection on Black-Scholes) across strikes and maturities, from Yahoo Finance quotes

![SPY implied volatility surface](figures/volatility_surface.png)

Python, NumPy, pandas, matplotlib, yfinance.

Hugo Tremblais
