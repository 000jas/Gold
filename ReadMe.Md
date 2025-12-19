# 🏆 Gold Price Prediction System (INR) — Accuracy-First Approach

An intelligent, production-grade gold price forecasting system designed to predict **short-term gold prices (1–3 days ahead)** in **₹/gram**, using historical price behavior, macroeconomic signals, and live market data.

This project prioritizes **realistic accuracy over theoretical purity**, following techniques actually used in financial forecasting systems.

---
#demo link
[demo video](https://drive.google.com/file/d/1y4MKGQijKe-kIj4t093dx3ylowsk2cF8/view?usp=sharing)

## 🚀 Key Highlights

- ✅ Predicts **gold prices for Day+1, Day+2, Day+3**
- ✅ Uses **historical gold price data (2015–2025)**
- ✅ Integrates **USD–INR macroeconomic influence**
- ✅ Fetches **live gold price & live USD–INR via APIs**
- ✅ Handles **regime shifts** (e.g. USDINR at new highs)
- ✅ Avoids unstable ML models (LSTM, raw XGBoost traps)
- ✅ Designed for **automation & production deployment**

---

## 🧠 Core Modeling Philosophy

> **Short-term financial prices should NOT be predicted as absolute values directly.**

Instead, this system:
1. Predicts **daily returns (%)**
2. Applies them to the **live market price**
3. Controls volatility using **realistic caps & damping**

This approach:
- Prevents unrealistic jumps
- Handles macro shocks correctly
- Matches real market behavior

---

## 📊 Data Sources

### 1️⃣ Historical Gold Prices
- Format: CSV
- Period: **2015 – 2025**
- Fields:
  - `price_gram`
  - `price_oz`
  - `date`
- Data is **irregularly sampled** (real-world market data)

### 2️⃣ USD–INR Historical Data
- Source: Yahoo Finance–style OHLC data
- Period: **2003 – 2023**
- Used only for **training macro relationships**

### 3️⃣ Live Market Data (APIs)
- **Live Gold Price API** → ₹/gram
- **Live USD–INR API** → real-time exchange rate

Live data is used **only at prediction time**, not for training.

---

## 🧮 Features Used

### Gold Price Features
- Lagged daily returns
- Short-term momentum (3-day)
- Recent volatility patterns

### Currency (USD–INR) Features
- **USD–INR returns**, not absolute levels  
  (robust to regime changes like USDINR = 90+)

---

## 🤖 Model Choice

### ✔️ Ridge Regression (Regularized Linear Model)

Why Ridge?

| Reason | Explanation |
|-----|------------|
| Stability | Works well on sparse, noisy financial data |
| Interpretability | No black-box behavior |
| Robustness | Does not explode on regime shifts |
| Accuracy | Outperforms tree & deep models here |

❌ Models intentionally avoided:
- LSTM / GRU (needs dense, regular time series)
- XGBoost / LightGBM (unstable on sparse price data)
- Pure trend extrapolation (dangerous)

---

## 🎯 Prediction Strategy

1. Train model to predict **daily return**
2. Apply predicted return to **live gold price**
3. Enforce:
   - **Daily return caps** (volatility control)
   - **Macro shock damping**
   - **Exponential decay for multi-day forecasts**

This produces:
- Directionally correct predictions
- Realistic price movement (₹100–₹300/day)
- No explosive compounding

---

## 📁 Project Structure

```
gold-price-prediction/
│
├── data/
│   ├── gold.csv              # Historical gold prices
│   ├── usdinr.csv            # Historical USD-INR data
│
├── src/
│   ├── preprocessing.py      # Gold data cleaning
│   ├── load_usdinr.py        # USD-INR loader
│   ├── merge_gold_usdinr.py  # Macro alignment
│
│   ├── live_gold_price.py    # Live gold API
│   ├── live_usdinr.py        # Live USD-INR API
│
│   ├── model_return_ridge.py # Return-based ML model
│   ├── forecast_return_model.py  # Final prediction logic
│
├── requirements.txt
├── README.md
```
---
#⚠️ Disclaimer

This project is for educational and research purposes only.
	•	Financial markets are inherently uncertain
	•	Predictions are probabilistic, not guarantees
	•	Do not use as sole basis for investment decisions

---
#Author
Ojas Dhapse
Github: 000jas


