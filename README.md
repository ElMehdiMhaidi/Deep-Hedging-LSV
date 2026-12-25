# Deep Hedging under Local Stochastic Volatility

**Worst-of barrier options on U.S. equity indices**

[**Public Home Page**](https://elmehdimhaidi.github.io/Deep-Hedging-LSV/)

[**Research Paper**](https://elmehdimhaidi.github.io/Deep-Hedging-LSV/research-paper.html) · [**Interactive Hedge Desk**](https://elmehdimhaidi.github.io/Deep-Hedging-LSV/hedge-desk.html)

## Research objective

Assess whether neural hedging policies improve monthly replication of a one-year worst-of down-and-out call on the S&P 500, Nasdaq-100 and Russell 2000, under proportional transaction costs and daily barrier monitoring.

## Data Sources and Characteristics

Market data were extracted from Bloomberg on 16 November 2026 and cover three US equity indices: S&P 500 (SPX), Nasdaq-100 (NDX) and Russell 2000 (RUT).

- **Historical prices:** ten years of daily observations, from November 2016 to November 2026 (2,513 observations per index).
- **Options data:** 1,943 option observations across multiple strikes and six maturities (1M, 3M, 6M, 9M, 1Y and 2Y).
- **Volatility indices:** VIX, VXN and RVX.
- **Interest rates:** USD SOFR data.

The dataset supports volatility surface construction, volatility models calibration, correlation regime estimation, historical drift estimation and risk-neutral pricing.

## Methodology

- **Market model:** correlated local stochastic volatility (LSV), calibrated to index option prices using Heston, SVI, Dupire and particle-based leverage calibration.
- **Benchmark:** Monte Carlo delta hedging.
- **Deep hedging:** feedforward MLP and recurrent GRU policies with quadratic or tail-sensitive objectives, trained through the simulated trading and transaction-cost dynamics.
- **Evaluation:** common simulated market paths, terminal hedging errors, expected shortfall, transaction costs, turnover and paired bootstrap uncertainty.

## Key findings

Across 512 common simulated test paths, the feedforward policy reduced hedging RMSE by **15.3%** and expected shortfall by **18.0%** relative to the Monte Carlo delta benchmark. The tail-sensitive GRU achieved the lowest sample expected shortfall, but its advantage over the feedforward policy was not statistically resolved.

## Interactive hedge desk

The dashboard provides a monthly replay of the hedging strategies, portfolio and cash-flow reconciliation, holdings, barrier proximity monitoring, transaction-cost sensitivity and CSV export.

## Author

**El Mehdi Mhaidi** — Master in Finance, emlyon business school · December 2026

Research project for educational and analytical purposes. This repository contains the paper and interactive research dashboard; it does not contain the training notebooks or original market-data exports.
