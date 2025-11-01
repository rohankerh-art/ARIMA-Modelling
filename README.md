# ARIMA-Modelling
This project applies time series forecasting techniques to model and predict the daily opening prices of Apple Inc. (AAPL) using the ARIMA (AutoRegressive Integrated Moving Average) model. It aims to analyse Apple's price history over the last 5 years and the autocorrelation of Apple's opening prices.

# Data Preparation
Apple's historical data is obtained through yfinance and sorted through pandas dataframe

# Stationary and First-Order Differentiating
To stabilize the mean and variance of the series, the first-order differencing technique was applied. The rolling mean and rolling standard deviation were computed before and after differencing to visually confirm the stationarity improvement. These transformations removed underlying trends, making the data suitable for ARIMA modeling.

# Model Development

An ARIMA(p, d, q) model was implemented using the statsmodels library, where:

*p* represents the autoregressive order,
*d* is the degree of differencing (set to 1),
*q* is the moving average order.

# Evaluation of Model
The predicted prices were plotted against actual test data to visualize forecast accuracy. Statistical metrics such as Mean Squared Error (MSE) and Root Mean Squared Error (RMSE) quantified the model’s performance. The reconstructed series displayed a realistic trend capture, though some deviation was observed during high-volatility periods.
