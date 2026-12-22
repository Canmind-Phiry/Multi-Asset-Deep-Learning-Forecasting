# Multi-Asset Deep Learning for Financial Forecasting

## Project Overview

This project investigates the application of deep learning techniques to financial time-series forecasting across five exchange-traded funds (ETFs). It examines whether historical market information and relationships between different asset classes can improve return prediction and support portfolio allocation decisions.

The analysis compares four neural network approaches: Multilayer Perceptron (MLP), Convolutional Neural Network with Gramian Angular Fields (CNN-GAF), individual Long Short-Term Memory (LSTM) networks, and a multi-output LSTM model.

Beyond forecasting accuracy, the project evaluates whether model predictions can be translated into practical investment strategies through an out-of-sample portfolio backtest.

## Research Objectives

The project seeks to:

1. Examine the historical behaviour, return distributions and relationships among the selected ETFs.
2. Compare the forecasting performance of different deep learning architectures.
3. Investigate whether combining information across multiple assets improves forecasting performance.
4. Evaluate forecast-based portfolio strategies against an equally weighted benchmark.

## Assets Covered

The analysis considers five ETFs representing different financial exposures.

| Ticker | Asset | Exposure |
|---|---|---|
| SPY | SPDR S&P 500 ETF | US equities |
| TLT | iShares 20+ Year Treasury Bond ETF | Long-term US government bonds |
| SHY | iShares 1-3 Year Treasury Bond ETF | Short-term US government bonds |
| GLD | SPDR Gold Shares | Gold |
| DBO | Invesco DB Oil Fund | Crude oil |

## Data and Methodology

Historical adjusted-price data were obtained from Yahoo Finance. The analysis uses daily observations and derives log returns for the time-series modelling.

The project covers:

- Exploratory data analysis and descriptive statistics.
- Return distributions, volatility and cross-asset correlations.
- Stationarity testing.
- Individual asset forecasting.
- Multi-asset forecasting using a shared model.
- Out-of-sample forecasting evaluation.
- Portfolio construction and backtesting.

The forecasting task focuses on predicting 25-day ahead returns.

## Model Architectures

Four model approaches are investigated:

- **MLP:** A feedforward neural network using historical return information.
- **CNN-GAF:** A convolutional neural network trained on Gramian Angular Field representations of financial time series.
- **Individual LSTM:** Separate recurrent neural networks for each ETF.
- **Multi-output LSTM:** A joint model that uses information across the five ETFs to generate multiple forecasts.

Model performance is assessed using forecasting error measures, including Root Mean Squared Error (RMSE).

## Selected Results and Visualisations

### 1. Historical Prices and Volatility

![ETF Prices and Volatility](results/figures/figure1_prices_volatility.png)

### 2. Cross-Asset Correlation

![ETF Correlation Matrix](results/figures/figure2_correlation_matrix.png)

### 3. Forecasting Performance

![Model RMSE Comparison](results/figures/figure3_model_rmse.png)

### 4. Individual and Multi-Output LSTM Comparison

![LSTM Comparison](results/figures/figure4_lstm_comparison.png)

### 5. Portfolio Performance

![Portfolio Performance](results/figures/figure5_portfolio_performance.png)

## Repository Structure

```text
Multi-Asset-Deep-Learning-Forecasting/
│
├── data/
│   ├── adjusted_prices_5etf.csv
│   └── README.md
│
├── notebooks/
│   ├── multi_asset_deep_learning_forecasting.ipynb
│   └── README.md
│
├── report/
│   └── README.md
│
├── results/
│   ├── figures/
│   │   ├── figure1_prices_volatility.png
│   │   ├── figure2_correlation_matrix.png
│   │   ├── figure3_model_rmse.png
│   │   ├── figure4_lstm_comparison.png
│   │   └── figure5_portfolio_performance.png
│   │
│   └── README.md
│
└── README.md
```

## Research materials
The accompanying research report contains the full academic discussion, methodology, figures and references. The notebook documents the data preparation, modelling and evaluation workflow.
- [Read the full research report (PDF)](report/Deep_Learning_for_Multi_Asset_Return_Forecasting_Final.pdf)
- [Explore the analysis notebook](notebooks/multi_asset_deep_learning_forecasting.ipynb)
- [View the research figures](results/figures/)
Data and references
Daily adjusted-price data for SPY, TLT, SHY, GLD and DBO were obtained from Yahoo Finance. The analysis draws on foundational work in deep learning, recurrent neural networks and time-series imaging, including:
- Goodfellow, I., Bengio, Y. and Courville, A. (2016). Deep Learning. MIT Press.
- Hochreiter, S. and Schmidhuber, J. (1997). “Long Short-Term Memory.” Neural Computation, 9(8), 1735–1780.
- LeCun, Y., Bottou, L., Bengio, Y. and Haffner, P. (1998). “Gradient-Based Learning Applied to Document Recognition.” Proceedings of the IEEE, 86(11), 2278–2324.
- Wang, Z. and Oates, T. (2015). “Imaging Time-Series to Improve Classification and Imputation.” Proceedings of IJCAI, 3939–3944.
- Aroussi, R. yfinance. Yahoo Finance data access library.
## Reproducibility

The analysis was developed using Python in Google Colab. The Jupyter notebook contains the data preparation, exploratory analysis, model development, evaluation and portfolio backtesting procedures.

The repository is organised to make the research process, supporting data and visual outputs accessible for review and further development.

## Disclaimer

This project is an academic and quantitative research exercise. The results are based on historical market data and should not be interpreted as investment advice or a guarantee of future performance.
