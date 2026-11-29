# Bartłomiej Mielcarz

MSc student in Applied Mathematics at Wrocław University of Science and Technology (graduating July 2027).
I'm looking for an internship or graduate role in quantitative research, quant development or machine learning.

## Selected projects

The first two are experiment journals: hypothesis, out-of-sample test, result with numbers, decision, including the negative results.

- **[perp-forecasting-research](https://github.com/bartox12/perp-forecasting-research)**: funding-rate and order-flow signals on Binance BTCUSDT perpetuals do not beat trading costs (best edge ~0.5 bp vs a 10 bp round trip), but realized volatility is forecastable out of sample (R² 80–85%).
- **[lob-microstructure-research](https://github.com/bartox12/lob-microstructure-research)**: a full day of the BTCUSDT order book rebuilt from 79M updates (100% match with reference snapshots); queue imbalance calls 67% of next mid-price moves, and a passive fill loses ~0.5 bp to adverse selection, 80× what the spread earns.
- **[volatility-forecasting](https://github.com/bartox12/volatility-forecasting)**: HAR wins the S&P 500 volatility forecasting contest, but its VaR limits are breached ~9% of days instead of 5%; GJR-t with filtered historical simulation is the only setup that passes every coverage test.
- **[FokkerPlanckPortfolio](https://github.com/bartox12/FokkerPlanckPortfolio)**: a Crank–Nicolson solver for the Fokker–Planck equation of portfolio wealth, matching the exact solution to 2×10⁻⁵ with second-order convergence, used to compare goal probabilities and tail risk across equity allocations.
- **[Stochastic-Processes](https://github.com/bartox12/Stochastic-Processes)**: mean first-passage time of diffusion with stochastic resetting; a Monte Carlo simulation matches the exact formula within 2%, and its 1.6% upward bias is traced to the discrete time step.

## Stack

- **Python:** NumPy, SciPy, pandas, Polars, DuckDB (SQL)
- **Statistics and ML:** statsmodels, arch, scikit-learn, PyTorch
- **Tooling:** uv, pytest, Jupyter, Git

## Contact

[LinkedIn](https://www.linkedin.com/in/bart%C5%82omiej-mielcarz-0ab0ab362/)
