# Options pricing in Python

Three notebooks I wrote while learning Python for market finance: Monte Carlo pricing, delta hedging, and an implied volatility surface built from real SPY option quotes.

The Black-Scholes functions (call, put, put-call parity check, Greeks, implied volatility by bisection) are coded from scratch and defined at the top of each notebook.

![SPY implied volatility surface](figures/volatility_surface.png)

## What's inside

| Notebook | Topic |
|---|---|
| [`01_monte_carlo.ipynb`](notebooks/01_monte_carlo.ipynb) | European, Asian and barrier options priced by simulation |
| [`02_delta_hedging.ipynb`](notebooks/02_delta_hedging.ipynb) | Hedging a short call by rebalancing the delta along a simulated path |
| [`03_volatility_surface.ipynb`](notebooks/03_volatility_surface.ipynb) | Implied volatility of SPY calls across strikes and maturities, from Yahoo Finance data |

## 1. Monte Carlo

Under Black-Scholes, S_T = S_0 · exp((r − σ²/2)·T + σ·√T·Z) with Z ~ N(0,1), and the price is the discounted average payoff.

- European call with a plain loop and a 95 % confidence interval (10,000 draws): 6.673, interval [6.435 ; 6.911]
- same call vectorised with NumPy (100 million draws): 6.706
- long straddle: 11.248 by simulation vs 11.246 with Black-Scholes
- Asian call on 6 fixings, down-and-out and up-and-in barrier calls

![Simulated paths](figures/monte_carlo_paths.png)

## 2. Delta hedging

I sell a call at its Black-Scholes price, buy delta shares, and rebalance the delta n times until maturity. The cash account earns the risk-free rate, and the function returns the final P&L of the hedged position.

## 3. Implied volatility surface

For each SPY expiry between 8 and 150 days:

1. download the call chain with `yfinance`
2. keep usable quotes: bid > 0, relative spread under 25 %, strikes between S and 1.2·S
3. take the mid price and invert Black-Scholes by bisection to get the implied vol
4. stack all expiries and plot vol against strike and maturity

The bisection checks the no-arbitrage bounds first (for a call, max(S − K·e^(−rT), 0) < C < S): outside them no volatility can explain the price, so the function returns `None`.

The surface is not flat: Black-Scholes assumes a single volatility, the market prices something else. The figure comes from quotes downloaded in November 2026.

## Next steps

- add out-of-the-money puts to get the left side of the smile
- run the delta hedging over many paths and study the P&L as rebalancing gets more frequent
- smooth the surface and check calendar arbitrage
- use the real rate curve and SPY's dividend yield instead of r = 4 % and q = 0

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebook 03 downloads live data, so run it while the US market is open (15:30 to 22:00 Paris time).

## Author

Hugo Tremblais
