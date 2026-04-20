# Stock Network Analysis using Yahoo Finance

## Overview

This project explores the interconnected behavior of stock markets by analyzing how different stocks move together. Using financial data sourced from Yahoo Finance, the project constructs a network representation of stocks, where relationships are defined based on statistical similarity (e.g., correlation).

The goal is to uncover:

- Hidden clusters of stocks  
- Market structure and sectoral linkages  
- Systemic relationships and co-movement patterns  

---

## 🚀 Features

- 📈 Data extraction using Yahoo Finance  
- 🔗 Correlation-based network construction  
- 🧠 (Optional) Machine Learning clustering for grouping stocks  
- 📊 Visualization of stock relationships  

### 📉 Key Financial Metrics:
- Returns  
- Volatility  
- Sharpe Ratio  
- Beta  
- Drawdowns  

---

## 🛠️ Tech Stack

- **Python**  
- **Pandas & NumPy** – Data processing  
- **Matplotlib / Seaborn** – Visualization  
- **NetworkX / Gephi** – Network analysis  
- **yfinance** – Financial data extraction  

---

## ⚙️ Methodology

### 1. Data Collection
- Fetch historical stock prices using Yahoo Finance  

### 2. Preprocessing
- Handle missing values  
- Normalize returns  

### 3. Feature Engineering
- Compute returns, volatility, and other metrics  

### 4. Network Construction
- Build correlation matrix  
- Apply thresholding to create edges  

### 5. Analysis
- Identify clusters  
- Detect influential stocks  

---
