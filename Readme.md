# Stock Price Prediction Using Time Series & Machine Learning
##Overview

This project builds an end-to-end data science pipeline to analyze and predict stock prices using historical market data. Daily OHLC data for multiple large-cap equities is collected from Yahoo Finance and processed for time-series analysis. Both traditional statistical models and modern machine learning techniques are applied to compare predictive performance.

## Objectives

Collect and preprocess historical stock price data

Perform exploratory data analysis to identify trends, seasonality, and volatility

Engineer meaningful time-series features

Develop and compare ARIMA and Gradient Boosting models

Evaluate models using standard error metrics

Analyze implications for data-driven trading strategies

Dataset

Source: Yahoo Finance (yfinance)

Stocks: AAPL, MSFT, GOOGL, AMZN, TSLA

Frequency: Daily (Business days)

Period: Jan 2022 – Jan 2024

Exploratory Data Analysis

Visualized price trends and return distributions

Analyzed volatility clustering using rolling statistics

Examined cross-asset correlations

Performed seasonal decomposition using a quarterly cycle

Feature Engineering

Key features engineered from historical prices:

Lagged prices (Lag-1, Lag-5)

Rolling averages (7-day, 21-day)

Momentum indicators

Daily returns

Rolling volatility (21-day)

These features were used to build machine learning–ready datasets.

Modeling Approach
ARIMA

Used as a baseline statistical time-series model

Parameters selected using ACF and PACF analysis

Captures linear temporal dependencies

Gradient Boosting (XGBoost)

Applied to capture non-linear relationships

Trained on engineered lag, trend, and volatility features

Hyperparameters tuned to optimize performance

Model Evaluation

Models were evaluated using:

RMSE (Root Mean Squared Error)

MAE (Mean Absolute Error)

MAPE (Mean Absolute Percentage Error)

Result:
Gradient Boosting significantly outperformed ARIMA, demonstrating better predictive accuracy and robustness.

Trading Implications

Gradient Boosting predictions can serve as short-term directional signals

Suitable for integration into systematic trading pipelines with proper risk controls

Models should be combined with volatility filters and transaction cost considerations

Limitations & Future Work

Limitations

No macroeconomic or news-based features

Transaction costs not considered

Single-asset focus

Future Enhancements

Walk-forward validation

Volatility modeling (GARCH)

Deep learning models (LSTM/Transformers)

Sentiment and volume-based features

Technologies Used

Python, Pandas, NumPy

yfinance

Statsmodels (ARIMA)

XGBoost

Scikit-learn

Matplotlib, Seaborn

Conclusion

This project demonstrates a robust pipeline for stock price prediction using both classical time-series analysis and machine learning. While ARIMA provides a useful baseline, Gradient Boosting delivers superior performance, highlighting the value of non-linear models in quantitative finance applications.