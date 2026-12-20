# Multi-Asset Deep Learning for Financial Forecasting

## Project Overview

This project examines the use of deep learning models to forecast financial returns across different asset classes. It investigates whether information from multiple exchange-traded funds (ETFs) can improve return prediction and support portfolio allocation decisions.

The analysis covers five ETFs representing equities, government bonds, gold and crude oil. Four neural network approaches are considered: Multilayer Perceptron (MLP), Convolutional Neural Network with Gramian Angular Fields (CNN-GAF), individual Long Short-Term Memory (LSTM) networks, and a multi-output LSTM.

The study also evaluates whether model forecasts can be translated into practical portfolio strategies through an out-of-sample backtest.

## Research Objectives

The project seeks to:

1. Examine the historical behaviour and relationships among selected ETFs.
2. Compare the forecasting performance of different deep learning architectures.
3. Assess whether a multi-output model benefits from information shared across assets.
4. Evaluate the investment performance of forecast-based portfolio strategies against an equally weighted buy-and-hold benchmark.

## Assets Covered

| Ticker | Asset exposure |
|---|---|
| SPY | US equities |
| TLT | Long-term US Treasury bonds |
| SHY | Short-term US Treasury bonds |
| GLD | Gold |
| DBO | Crude oil |

## Data and Methodology

Historical adjusted-price data were obtained from Yahoo Finance. The dataset covers January 2008 to December 2022, with the period from 2018 to 2022 reserved for out-of-sample evaluation.

The analysis includes exploratory data analysis, return transformations, correlation analysis, volatility assessment and stationarity testing.

A 40-trading-day input window is used to forecast returns over a 25-trading-day horizon.

### Models

- **MLP:** Establishes a feedforward neural network benchmark.
- **CNN-GAF:** Uses Gramian Angular Field representations to capture patterns in transformed time-series data.
- **Individual LSTM:** Models the temporal behaviour of each ETF separately.
- **Multi-output LSTM:** Uses information from all five ETFs to generate joint return forecasts.

### Portfolio Evaluation

Forecasts are assessed using standard regression metrics, including RMSE, MAE and R².

The portfolio analysis compares forecast-based allocation strategies with an equally weighted buy-and-hold portfolio. Performance is examined using cumulative returns and risk measures, including maximum drawdown.

## Repository Structure

```text
├── data/        Historical ETF price data
├── notebooks/   Jupyter notebook and model implementation
├── report/      Academic research report
└── results/     Model evaluation and portfolio outputs
    └── figures/ Visualisations from the analysis
```

## Tools and Libraries

The project uses Python and the following principal libraries:

- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- yfinance
- Statsmodels
- pyts

## Reproducibility

The main analysis is provided in the Jupyter notebook under `notebooks/`.

The notebook contains the data preparation, exploratory analysis, model development, forecasting evaluation and portfolio backtesting procedures.

Historical market data may be updated by the data provider. Re-running the analysis may therefore produce different results if the underlying data change.

## Scope and Limitations

The study is based on historical observations and a defined out-of-sample testing period. Forecasting performance should not be interpreted as a guarantee of future investment returns.

The results are also subject to model specification, data availability, market conditions and the assumptions used in portfolio construction.

## Data Source

Yahoo Finance – Historical ETF market data.

## Author

Canan Phiri

Mathematics Educator | Researcher | Quantitative Analyst

GitHub: [Cananmd-Phiry](https://github.com/Cananmd-Phiry)
