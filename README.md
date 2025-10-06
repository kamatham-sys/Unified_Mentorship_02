# Stock Market Analysis Project

This project analyzes and compares the stock performance of Apple, Microsoft, Netflix, and Google using data science and machine learning techniques.

## Objectives
- Explore and visualize stock price trends.
- Calculate moving averages and volatility for different stocks.
- Perform correlation analysis between stock prices.
- Predict next-day stock prices using machine learning.

## Dataset
- `stocks.csv`: Covers February 2023 to May 2023; 248 rows, 8 columns; no missing values.
- Includes Open, High, Low, Close, Adj Close, Volume for each company.

## Methodology
- EDA with distribution plots, boxplots, and line charts.
- Calculation of 10-day moving averages and rolling volatility.
- Correlation matrices and heatmaps for inter-stock analysis.
- Linear Regression model for predicting future prices (AAPL as the example).

## Results & Insights
- Clear upward trends for most stocks; notable volatility in Netflix.
- Apple and Microsoft show strong correlation (r ≈ 0.9).
- The linear regression model achieves high R² for next-day prediction, but advanced models are recommended for long-term forecasts.

## Future Work
- Implement LSTM/GRU for improved prediction.
- Use macroeconomic indicators and build real-time dashboards.
