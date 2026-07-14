#  Time Series Forecasting Project

This notebook implements an advanced, end-to-end time series forecasting project in Python. The Tourism dataset contains 366 monthly time series, each with a forecasting horizon of 24 months. We focus our detailed modeling pipeline on a sample series (`T1`).

The notebook is structured into six distinct phases:
1. **Data Ingestion & Preprocessing**: Parse the `.tsf` file, align series with different start dates, partition the data (train/test), and apply scaling/variance stabilization.
2. **Exploratory Data Analysis (EDA) & Stationarity**: Seasonal decomposition, ADF/KPSS stationarity tests, first-order differencing, and ACF/PACF charts.
3. **Hyperparameter Optimization & Grid Search**: Search optimal non-seasonal parameters via grid search and optimal seasonal parameters via Auto-ARIMA.
4. **The Statistical Modeling Pipeline**: Fit AR, MA, ARMA, ARIMA, SARIMA, and SARIMAX using the dynamically identified optimal orders.
5. **Advanced/Modern Extensions**: Implement XGBoost machine learning alternative with lagged features and recursive forecasting.
6. **Evaluation & Visualization**: Model performance comparison using RMSE, MAE, and MAPE metrics, and visual forecast overlapping charts.