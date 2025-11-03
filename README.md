# 💹 LSTM-RNN & ARIMAX-AR Models for Financial Time-Series Forecasting  

## 🧠 Project Overview  
This project demonstrates the application of **machine learning** and **deep learning** models to **financial time-series forecasting**, focusing on stock price and trend prediction.  
It explores and compares the performance of **statistical models (AR, ARIMAX)** with **neural network architectures (RNN, LSTM)**.  
The goal is to understand how traditional econometric methods and modern AI techniques differ in capturing patterns, volatility, and dependencies in market data.  

---

## 📊 Models Implemented  

| Category | Model | Description |
|-----------|--------|-------------|
| **Classical Statistical Models** | AR (AutoRegressive) | Forecasts current value based on past lagged observations. |
|  | ARIMAX (AutoRegressive Integrated Moving Average with Exogenous Variables) | Enhances ARIMA by including external (macro/technical) predictors. |
| **Deep Learning Models** | RNN (Recurrent Neural Network) | Captures temporal dependencies using hidden recurrent states. |
|  | LSTM (Long Short-Term Memory) | Overcomes vanishing gradient problem; models long-term dependencies in financial data. |

---

## 🧩 Workflow  

1. **Data Collection & Preprocessing**  
   - Historical price/time-series data (e.g., Yahoo Finance, NSE/BSE, or CSV input).  
   - Feature scaling, normalization, train-test split.  

2. **Exploratory Data Analysis (EDA)**  
   - Visualization of trends, moving averages, autocorrelation, and volatility.  
   - Stationarity check using ADF (Augmented Dickey-Fuller) test.  

3. **Model Training**  
   - AR, ARIMAX: trained via `statsmodels`.  
   - RNN, LSTM: implemented using `TensorFlow`/`Keras`.  
   - Evaluation based on MSE, RMSE, and MAE.  

4. **Forecasting & Comparison**  
   - Short-term vs long-term horizon prediction.  
   - Comparison charts of predicted vs actual values.  

5. **Performance Visualization**  
   - Matplotlib & Seaborn plots for trend overlay and error analysis.  

---

## 🚀 Results & Insights  

- **LSTM** consistently outperformed traditional models on volatile stock series.  
- **ARIMAX** performed strongly for stationary data with macro indicators.  
- Deep models captured **nonlinear patterns** that AR/ARIMAX missed.  
- Demonstrates how **hybrid modeling** (ARIMAX + LSTM) can yield robust forecasts.  

---







