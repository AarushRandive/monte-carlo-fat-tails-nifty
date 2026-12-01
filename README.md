# Monte Carlo Option Pricing and Risk on NIFTY 50: When the Bell Curve Lies

> **Status: work in progress.** This is a first-year student research project. Items in the roadmap are goals, and we tick them off as we complete and verify them.

## What is this project about?

Most textbook finance models assume stock returns follow a normal (bell curve) distribution. Real markets don't: extreme days happen far more often than a bell curve predicts. These "fat tails" matter for pricing options and measuring risk.

We use Monte Carlo simulation (generating thousands of random possible futures) to:

1. Price options and check our code against the Black-Scholes formula
2. Price exotic options where no simple formula exists
3. Test how much the answers change when we replace the normal assumption with fat-tailed models fitted to real NIFTY 50 data
4. Compare Value-at-Risk (VaR) models by backtesting which one fails less often

## Roadmap

- [ ] Learn basics: random walks, Monte Carlo, Geometric Brownian Motion, Black-Scholes
- [ ] Simulate stock prices with Geometric Brownian Motion
- [ ] Price a European call option by Monte Carlo and verify against Black-Scholes
- [ ] Add variance reduction (antithetic variates, control variates)
- [ ] Price an exotic option (Asian or barrier)
- [ ] Download and clean NIFTY 50 daily data
- [ ] Show fat tails in real returns
- [ ] Fit a Student-t model or bootstrap real returns
- [ ] Compute 99% VaR under each model and backtest (Kupiec test)
- [ ] Write the report and publish a preprint

## Repository structure

```
notebooks/   Jupyter notebooks for experiments
src/         Reusable Python code
data/        Data files (or scripts to download them)
figures/     Plots used in the report
paper/       Report drafts
```

## Getting started

```
git clone https://github.com/AarushRandive/monte-carlo-fat-tails-nifty.git
cd monte-carlo-fat-tails-nifty
pip install -r requirements.txt
jupyter notebook
```

## Team

- Aarush 
- Srijeeth
- Anvyesh

## Contributing

Each person works on their own branch and opens a pull request. A teammate reviews it before it is merged into `main`.

## Disclaimer

This is an educational project. Nothing here is financial advice.

## License

MIT (to be added)
