# Options pricing in Python

<p align="center">
  <img src="figures/volatility_surface.png" alt="Implied volatility surface of SPY" width="608">
</p>

<p align="center"><em>Implied volatility of SPY, built from 1,702 option quotes on 14 expiries. Market close of 18 December 2026.</em></p>

This project turns market option quotes into an implied volatility surface, then prices exotic options and structured products by Monte Carlo. Black-Scholes, the volatility inversion and the simulations are coded by hand.

## Notebooks

| Notebook | Content | Result |
|---|---|---|
| [01 Monte Carlo](notebooks/01_monte_carlo.ipynb) | European, Asian and barrier options | European call: 6.7056 with 100 million paths, 6.7048 with Black-Scholes |
| [02 Delta hedging](notebooks/02_delta_hedging.ipynb) | Short call hedged every day with the stock | Final P&L on one simulated path |
| [03 Volatility surface](notebooks/03_volatility_surface.ipynb) | Implied volatility of SPY by strike and maturity | 1,702 quotes, 14 expiries |
| [04 Autocall](notebooks/04_autocall.ipynb) | 5-year Athena autocall | Par coupon of 8.6% per year |
| [05 Worst-of](notebooks/05_worst_of.ipynb) | Call on the worst of 4 assets, correlated with Cholesky | 5.5% on index ETFs, 0.6% on weakly correlated stocks |
| [06 Rate risk](notebooks/06_rate_risk.ipynb) | Regression of a US Treasury ETF on the 10-year yield | About 12% loss for +100 bp, R² of 79% |

## What the surface shows

- **A strong skew.** At 33 days, implied volatility is 24.6% for a strike at 90% of the spot, 14.8% at the money and 12.2% at 104%. Protection against a fall is expensive.
- **A skew that flattens with maturity.** The gap between the 90% strike and the money goes from 9.8 points at 33 days to 5.5 points at 131 days.
- **More volatility at longer maturities.** At the money, it rises from 14.8% at 33 days to 17.2% at 131 days.

## Calibration choices

| Step | Choice | Why |
|---|---|---|
| Options | Puts below the spot, calls above | Out-of-the-money options are usually more liquid, and early exercise matters less for them |
| Price | Middle of the bid and the ask | The last trade can be hours old |
| Quality | Bid above zero, spread below 25% of the mid price | With a wide spread, the price is uncertain, and so is the volatility |
| Range | Strikes from 80% to 120% of the spot, 8 to 150 days | Close to expiry, a small price error becomes a large volatility error |
| Arbitrage bounds | Prices outside the bounds are dropped | No volatility can reproduce them |
| Inversion | Bisection between 0.001% and 300%, down to a price error of 1e-8 | The price always rises with volatility, so bisection always converges. Newton's method divides by vega, which is almost zero far from the money |
| Outliers | Volatilities below 5% or above 60% are dropped | Such values usually come from bad quotes |
| Strike axis | Moneyness K/S | Surfaces built on different days can be compared |
| Interpolation | Cubic between the quotes, nearest quote where there are none | A complete surface over the whole range |

The arbitrage bounds, with S the spot, K the strike, r the rate and T the maturity:

```
call:  max(S - K * exp(-r*T), 0)  <  price  <  S
put:   max(K * exp(-r*T) - S, 0)  <  price  <  K * exp(-r*T)
```

## Known limits

1. **Day count.** T is the number of whole days between the download and the expiry. These quotes were downloaded on Saturday 19 December with Friday's closing prices, so T is two days too short. The 8-day volatilities are about 12% too high in relative terms (sqrt(10/8) = 1.12), the 131-day ones less than 1%.
2. **Forward.** The rate is 4% for every maturity and dividends are ignored. This is not exactly the forward used by the market, so puts and calls do not meet perfectly at the money: calls come out up to 0.7 volatility point higher.
3. **Early exercise.** SPY options are American, while Black-Scholes prices European options. Using out-of-the-money options reduces the error but does not remove it.
4. **Data.** One snapshot from Yahoo Finance, with no filter on volume or open interest. The spot and the option quotes may not be taken at exactly the same time.
5. **Arbitrage between quotes.** Each quote is checked alone. Nothing guarantees that the interpolated surface is free of arbitrage between strikes or between maturities.
6. **Areas without quotes.** About 11% of the surface has no quote, mostly far strikes at short maturities. It takes the value of the nearest quote, which makes the steps along the edges.
7. **Structured products.** The autocall uses a flat 20% volatility, although its protection barrier is at 60% of the initial level, where the skew matters most. The worst-of uses historical volatilities and correlations, not implied ones. Dividends and issuer credit risk are ignored.

## Next steps

1. **Forward and day count.** Measure T from the time of the quotes, and use the forward implied by put-call parity for each expiry.
2. **SVI.** Fit each expiry with a smooth curve, then check for arbitrage between strikes and between maturities.
3. **Dupire local volatility.** Extract the local volatility from the SVI surface, simulate with it, and check that it gives back the market prices of vanilla options.
4. **Heston stochastic volatility.** Calibrate it on the same quotes and compare it with Dupire. Both can be fitted to today's surface, but they imply different future smiles, which changes the price of barrier options and autocalls.
5. **Products with the skew.** Reprice the autocall and the worst-of with these models, and measure the gap with a flat volatility.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

The quotes behind the figure are saved in `data/nappe_spy.csv`, so the surface can be redrawn without downloading anything.

Hugo Tremblais
