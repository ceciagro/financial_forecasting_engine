# **Financial Forecasting Engine – LSTM + Random Forest (NVDA 2024)**
### **Bilingual Project – English + Spanish**  
### **Professional Time-Series Forecasting | Feature Engineering | Backtesting | Trading Strategy Evaluation**

This project implements a **complete financial forecasting engine** using both **Deep Learning (LSTM)** and **Machine Learning (Random Forest)**.  
It includes full **feature engineering**, **modeling**, **evaluation**, and a **trading backtesting module** to measure real financial performance beyond error metrics.

Built as a professional portfolio project for real financial Data Science and Upwork applications.

---

## 📌 **1. Project Summary (English)**

This repository contains a full end-to-end system to forecast stock prices using:

- **Univariate LSTM model** (predicting future NVDA prices)
- **Random Forest baseline** with engineered financial features
- **Backtesting framework** to evaluate a trading strategy
- **Financial performance metrics** (ROI, cumulative returns, directional strategy accuracy)

### **Key Deliverables**
- Clean dataset of NVDA prices (2024)
- Feature-engineered time-series dataset
- LSTM forecasting model
- Random Forest baseline model
- Trading strategy simulation
- Market vs Strategy cumulative return comparison
- Professional notebook with English + Spanish explanations

---

## 📌 **2. Resumen del Proyecto (Español)**

Este repositorio implementa un sistema completo para predecir precios de acciones utilizando:

- **Modelo LSTM univariado**
- **Modelo baseline Random Forest** con ingeniería de atributos financieros
- **Backtesting de estrategia de trading**
- **Métricas financieras reales** (ROI, retornos acumulados)

### **Entregables principales**
- Dataset limpio de NVDA (2024)
- Dataset enriquecido con medias móviles, volatilidad y lags
- Modelo LSTM para forecasting
- Modelo Random Forest para baseline ML
- Simulación de estrategia de trading
- Comparación de retornos vs mercado
- Notebook profesional bilingüe

---

## 📂 **3. Project Structure**

```text

financial_forecasting_engine_lstm_rf/
│
├── data/
│   ├── raw/
│   │    └── acciones_2024_limpio.csv
│   ├── processed/
│
├── notebooks/
│   └── financial_forecasting_engine.ipynb
│
├── src/
│   ├── data_prep.py
│   ├── feature_engineering.py
│   ├── models/
│   │      ├── lstm_model.py
│   │      ├── rf_model.py
│   └── backtesting.py
│
└── README.md

```
---

## Installation

### Option A — Standard (Python 3.11)
Use this if you only want the Random Forest model.

### Option B — Full (with LSTM + GPU, macOS only — requires Python 3.10)
Use this if you want to run the LSTM model.

---

## 📊 **4. Feature Engineering**

The project creates several financial predictors:

### **Engineered Features**
- Daily returns  
- 7-day and 14-day moving averages  
- 7-day and 14-day rolling volatility  
- Lags: 1, 3, 5, 7 days  
- Targets for forecasting:  
  - **Target_7** → price in 7 days  
  - **Target_14** → price in 14 days  

---

## 🤖 **5. Models Included**

### **A. LSTM (Long Short-Term Memory)**  
- Univariate forecasting  
- 30-day input window  
- Scaled with MinMax  
- Predicts next price  
- Example results:

Train RMSE: 7.96 USD
Test  RMSE: 4.83 USD
Train MAE:  6.61 USD
Test  MAE:   4.13 USD

---

### **B. Random Forest Baseline**

Uses all engineered features.
RF 7-day:  Test RMSE ≈ 20.37
RF 14-day: Test RMSE ≈ 23.62

This shows the LSTM captures temporal dynamics more effectively.

---

## 📈 **6. Backtesting Logic**

### **Market returns**
Percentage change of actual prices.

### **Strategy rule**
Go **long** when the model predicts the price will go up:

Signal = 1 if Predicted(t+1) > Predicted(t)
0 otherwise

### **Strategy return**
Return × Signal

### **Cumulative performance**
Calculated for both:

- Market (buy & hold)
- Model-based strategy

---

## 💰 **7. Financial Performance Metrics**  
(Example values inside the notebook)

- Total Market Return  
- Total Strategy Return  
- Cumulative curves for comparison  
- Directional accuracy of model  
- ROI over test period

---

## 🧪 **8. Notebook (Bilingual Tutorial)**

The notebook includes:

- Step-by-step explanations  
- Clean code sections  
- English + Spanish markdown  
- Visualization of predictions  
- Backtesting plots  
- Financial interpretation aimed at Upwork clients

---

## 🚀 **9. Next Steps (Optional Enhancements)**

- Convert LSTM to **multivariate** (using engineered features)  
- Add **Sharpe Ratio**, **Max Drawdown**, **Volatility**  
- Deploy **Streamlit dashboard**  
- Integrate **yfinance** for real-time data  
- Package pipeline as a Python module  
- Add CI/CD for production deployment  

---

## 📌 Credential Summary

### **Author**
**Cecilia Ledesma**

### **Contact**
- **Email:** cecledesma@gmail.com  

### **Profiles**
- **GitHub:** https://github.com/ceciagro  
- **Upwork:** https://www.upwork.com/freelancers/cledesma  

### **Specializations / Especializaciones**
- Deep Learning (LSTM)  
- Time Series Forecasting  
- Financial Modeling  
- MLOps  

---