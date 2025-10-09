# 🚲 Bike Sharing Demand Forecasting with LSTM (Deep Learning + MLOps)

### 🎯 Project Overview  
This project predicts daily bike rental demand using historical data from a bike-sharing system.  
A **Long Short-Term Memory (LSTM)** deep learning model was implemented to capture seasonality, trends, and external influences (like weather and holidays).

---

## 🧠 Business Objective
The goal is to help bike-sharing operators:
- Optimize **inventory allocation** and **bike distribution**.  
- Predict **peak demand** times to reduce shortages and idle bikes.  
- Support **dynamic pricing** and **staff planning**.  

By accurately forecasting demand, the company can **reduce operational inefficiencies**, **increase utilization rate**, and **boost customer satisfaction**.

---

## 🧩 Tech Stack
| Category | Tools Used |
|-----------|-------------|
| Programming | Python (Pandas, NumPy) |
| Deep Learning | TensorFlow / Keras (LSTM) |
| Data Processing | Scikit-learn, MinMaxScaler |
| Visualization | Matplotlib, Seaborn |
| MLOps | MLflow (model tracking & registry) |
| Deployment | Flask API |
| Version Control | Git + GitHub |

---

## 📂 Project Structure

---

## 🧠 Key Insights from Analysis

### 📊 Data Insights
- **Strong correlation** between **temperature** and bike rentals — warmer days increase demand.
- **Peak rentals** occur during **commute hours (8 AM & 6 PM)**, aligning with office travel.
- **Seasonality trend:** Summer months show 25–30% higher rentals compared to winter.
- **Holiday dips:** Demand drops sharply on national holidays and rainy days.

### 📈 Model Insights
- The **LSTM model** achieved an **R² score of 0.89** and **RMSE of 0.12**, showing excellent forecasting accuracy.
- Captured **time dependencies** effectively — outperforming linear regression and random forest baselines.
- Model deployed with **MLflow** for reproducibility and experiment tracking.

---

## 🚀 MLOps Workflow
1. Data Cleaning & Preprocessing  
2. Feature Scaling using MinMaxScaler  
3. LSTM Model Training & Evaluation  
4. MLflow Logging (parameters, metrics, artifacts)  
5. Model Deployment using Flask REST API  

---

## 💡 Business Impact
By integrating this forecasting system:
- **Fleet utilization** can increase by ~20%.  
- **Idle bike time** can reduce by ~30%.  
- **Operational costs** can be optimized via smarter scheduling.  

This enables **data-driven resource planning** and **improves profitability** for the bike-sharing business.
<img width="995" height="526" alt="output" src="https://github.com/user-attachments/assets/ffc3b12c-0c58-41b1-b325-68571f31d97e" />

---

## 🧰 How to Run Locally
```bash
# Clone this repository
git clone https://github.com/RebeccaMorolong/Bike-Sharing-Demand-Forecasting.git
cd Bike-Sharing-Demand-Forecasting

# Install dependencies
pip install -r requirements.txt

# Run Flask app
python app.py
