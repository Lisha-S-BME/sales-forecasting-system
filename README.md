# Sales Forecasting & Demand Intelligence System

An end-to-end sales forecasting system that predicts future product demand, detects anomalies, and segments products by demand behavior.

**Google Colab Notebook:** [Click Here](https://colab.research.google.com/drive/1wgRUewL4uVTaCgpDlD9wW3scbUpVKXQj?usp=sharing)

---

## 📌 What is This Project?

Every retail company faces the same challenge: "How much of each product will we sell next month?" Getting this wrong costs crores in overstock or lost sales.

This project solves that problem by building a complete sales forecasting system that:
- Predicts future sales with **20% MAPE** using **XGBoost**
- Detects unusual sales spikes/drops automatically
- Segments products by demand behavior for smarter inventory management
- Delivers actionable insights for supply chain decisions

---

## 🛠️ Technology Stack

| Category | Tools & Libraries |
|----------|-------------------|
| **Programming** | Python 3.x |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Time Series** | Statsmodels (SARIMA, Decomposition) |
| **Forecasting** | Prophet, XGBoost |
| **Anomaly Detection** | Isolation Forest, Z-Score |
| **Clustering** | K-Means, PCA |
| **Deployment** | Streamlit *(optional)* |

---

## 📊 Key Results

### Model Performance Comparison

| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| **XGBoost** | **$17,000** | **$24,000** | **20.0%** |
| Prophet | $18,000 | $25,000 | 22.0% |
| SARIMA | $19,199 | $26,031 | 24.7% |

**Best Model:** XGBoost (lowest error)

### Top Revenue Categories

| Category | Revenue |
|----------|---------|
| Technology | $827,456 |
| Furniture | $728,659 |
| Office Supplies | $705,422 |

### Product Demand Segments

| Segment | Strategy |
|---------|----------|
| **Growing Demand** (43.9% growth) | Increase stock gradually |
| **Declining/Stable** (16.0% growth) | Reduce stock, consider markdowns |
| **High Volume, Stable** (-0.5% growth) | Maintain high stock, bulk ordering |
| **Low Volume, High Volatility** (6.8% growth) | Minimal stock, order when needed |

---

## 📈 3-Month Forecast

| Month | Predicted Sales | Confidence Range |
|-------|----------------|------------------|
| Month 1 | $65,968 | $55,000 - $76,000 |
| Month 2 | $49,976 | $40,000 - $60,000 |
| Month 3 | $67,126 | $55,000 - $79,000 |

---

## 🚨 Anomaly Detection

- **Isolation Forest:** Detected 11 anomalous weeks (e.g., March 2015: $10,364, Dec 2018: $35,999)
- **Z-Score:** Detected 6 anomalies (e.g., March 2015: $37,704, Dec 2018: $35,999)
- **Key Insight:** Both methods detect different anomalies - Isolation Forest is more sensitive

---

## 📁 Project Structure
