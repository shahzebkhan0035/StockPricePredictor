# Hybrid Stock Price Prediction System

## Overview

The **Hybrid Stock Price Prediction System** is a Machine Learning and Deep Learning based project that predicts whether a stock price will move **Higher 📈** or **Lower 📉** on the next trading day.

The system combines:

* **Random Forest Classifier** (Machine Learning)
* **LSTM Neural Network** (Deep Learning)

to analyze historical stock market data and technical indicators.

The project also includes an interactive **Streamlit Dashboard** for visualization and prediction.

---

# Features

## Data Collection

* Fetches real-time historical stock data using `yfinance`
* Supports any stock ticker (AAPL, TSLA, NVDA, etc.)

## Technical Indicators

The following indicators are calculated:

* SMA 20
* SMA 50
* RSI (Relative Strength Index)
* MACD (Moving Average Convergence Divergence)

## Machine Learning Models

### Random Forest Classifier

* Baseline ML model
* Feature importance analysis

### LSTM Neural Network

* Time-series forecasting
* Two hidden LSTM layers
* Dropout regularization

## Visualization

* Interactive candlestick chart using Plotly
* Accuracy metrics
* Feature importance table

## Streamlit Dashboard

Interactive UI for:

* Entering stock ticker
* Selecting date range
* Running predictions
* Viewing charts and model outputs

---

# Technologies Used

* Python
* Streamlit
* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy
* Plotly
* yfinance
* Joblib

---

# Project Structure

```text
StockPricePredictorProject/
│
├── app.py
├── requirements.txt
├── README.md
├── random_forest_model.pkl
├── scaler.pkl
└── best_lstm_model.h5
```

---

# Installation

## 1. Clone the Repository

```bash
git clone <your-repository-url>
```

---

## 2. Navigate to Project Folder

```bash
cd StockPricePredictorProject
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Running the Application

## Start Streamlit App

```bash
py -m streamlit run app.py
```

OR

```bash
python -m streamlit run app.py
```

---

# How the System Works

## Step 1 — Fetch Historical Data

The system downloads 5 years of historical stock data using Yahoo Finance.

## Step 2 — Feature Engineering

Technical indicators are calculated:

* SMA 20
* SMA 50
* RSI
* MACD

## Step 3 — Data Normalization

Data is normalized using `MinMaxScaler`.

## Step 4 — Time-Series Split

The dataset is split chronologically to avoid data leakage.

```python
X_train = X[:split]
X_test = X[split:]
```

## Step 5 — Model Training

### Random Forest

Used for:

* Baseline classification
* Feature importance analysis

### LSTM

Used for:

* Sequential learning
* Time-series forecasting

---

# Why Time-Series Split Matters

Traditional random train-test splitting causes:

* Future data leakage
* Unrealistic performance

This project follows the **Golden Rule of Quantitative Finance**:

> Never train on future data.

---

# Why Predict Direction Instead of Price?

Stock prices are highly non-stationary.

Instead of predicting exact prices, this project predicts:

```text
UP (1)
DOWN (0)
```

This improves model stability and performance.

---

# Feature Importance

The Random Forest model identifies which indicators contribute most to predictions.

Example:

| Feature | Importance |
| ------- | ---------- |
| RSI     | 0.28       |
| MACD    | 0.24       |
| Volume  | 0.18       |

---

# Future Improvements

Possible enhancements:

* Transformer-based models
* Sentiment analysis from news
* Reinforcement learning
* Portfolio optimization
* Real-time prediction API
* Multi-stock portfolio prediction

---

# Disclaimer

⚠️ **Past performance is not indicative of future results.**

This project is for:

* Educational purposes
* Research purposes

It should **NOT** be considered financial advice.

---

# Author

Shahzeb Khan