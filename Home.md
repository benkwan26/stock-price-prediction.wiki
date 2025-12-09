# Overview
This report presents the development and evaluation of a Long Short-Term Memory (LSTM) neural network for forecasting daily stock closing prices. The project demonstrates an end-to-end workflow that includes data acquisition, preprocessing, model design, model training, and performance evaluation. Apple Inc. (AAPL) is used as the target asset due to its popularity and availability of historical market data.

The objective of this work is to provide a clear, minimal, and reproducible example of applying deep learning techniques to financial time-series forecasting.

# Data Acquisition
Historical price data for AAPL was downloaded using the `yfinance` library. The dataset includes daily closing prices beginning January 1, 2020. Only the Close price was used as the forecasting variable.

To prepare the data for neural network training:
- The closing prices were normalized using StandardScaler.
- A sliding window approach was applied, where each input sequence consisted of 30 consecutive days of normalized closing prices.

A total data split of 80% training and 20% testing was applied.

# Model Architecture
The forecasting model is based on a sequential LSTM structure implemented in `PyTorch`. The network consists of:
- Input dimension: 1 feature (closing price)
- LSTM hidden dimension: 64 units
- Number of LSTM layers: 2
- Output dimension: 1 predicted value

A fully connected (linear) output layer transforms the final hidden state into the predicted closing price for the next time step.

# Training Procedure
The network was trained for 1000 epochs using:
- Loss Function: Mean Squared Error (MSE)
- Optimizer: Adam (learning rate 0.001)
- Batching: Full-window batches (no mini-batching)
- Initialization: Hidden and cell states set to zero for each batch

# Evaluation
After training, the model was used to generate predictions for the test portion of the dataset. The outputs were transformed back to real price values through inverse scaling.

Performance was assessed using Root Mean Squared Error (RMSE):
- Training RMSE: Computed using predictions on the training sequences
- Testing RMSE: Computed on unseen data

These metrics provide a direct measure of the model’s average prediction error.

# Results
Two visualizations were produced to illustrate the model’s performance:

## Actual vs. Predicted Prices
The first plot compares the model’s predicted closing prices against the actual observed values. The results show that the LSTM model is capable of capturing the general trend and short-term fluctuations in AAPL’s price movements, although a day late. This delay showcases that the model is not predicting stock prices but rather reacting to the actual prices and adjusting based on that.

## Prediction Error
The second plot presents daily prediction errors alongside a horizontal line indicating the test RMSE. The error values show reasonable stability, with occasional spikes aligned with sharp market movements—an expected challenge for single-variable models.

![alt text](https://github.com/benkwan26/stock-price-prediction/blob/main/figures/Figure_1.png "Actual vs Predicted Prices")

# Conclusion
This project illustrates a complete, minimal implementation of time-series forecasting using an LSTM network. Despite its simplicity, the model produces meaningful predictions and demonstrates how neural networks can learn temporal dependencies in financial data.