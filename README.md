# Customer Lifetime Value (CLV) Forecasting

This project forecasts **Customer Lifetime Value (CLV)** using both **probabilistic modeling** and **machine learning**, providing insights into customer behavior, revenue forecasting, and customer segmentation.

---

## 📌 Project Overview

Customer Lifetime Value (CLV) estimates the total revenue a business can expect from a customer over their relationship with the company.

This project compares two different approaches for CLV prediction:

### 1. Probabilistic Model (Lifetimes Library)

- Uses historical customer transaction behavior.
- Models purchase frequency and customer churn.
- Suitable for long-term strategic customer valuation.
- Based on the BG/NBD framework for repeat purchase prediction.

### 2. Machine Learning Model (XGBoost)

- Uses engineered transaction-level features.
- Learns complex nonlinear relationships.
- Produces more accurate spending predictions.
- Best suited for short-term revenue forecasting.

---

## 🔑 Key Insights

### 💰 Revenue Forecast

- Predicted **£4.5M** revenue over the next **6 months**.
- Top 10 customers are expected to generate between **£36k and £129k** each.

### 👥 Customer Segmentation

| Segment | Customer Share | Average 6-Month CLV |
|----------|---------------:|--------------------:|
| Top Tier | 25% | ~£2,349 |
| Mid Tier | 50% | ~£327 |
| Low Tier | 25% | ~£82 |

### 📈 High-Value Customer Profile

- Majority of high-value customers are located in the **United Kingdom**.
- High-value customers tend to purchase from a focused set of premium, higher-margin products.
- Low-value customers generally purchase a wider variety of lower-value products.
- One of the most preferred products among high-value customers is the **Regency Cake Stand**.

---

## 📊 Model Comparison

| Model | RMSE | MAE | Best For |
|-------|------:|----:|----------|
| Lifetimes (BG/NBD) | ~3182 | ~434 | Long-term strategic CLV estimation |
| XGBoost | *(Add your RMSE)* | *(Add your MAE)* | Short-term revenue prediction |

---

## 🚀 Project Workflow

1. Data Cleaning & Preprocessing
2. RFM Feature Engineering
3. Customer Transaction Analysis
4. CLV Modeling using Lifetimes (BG/NBD)
5. Feature Engineering for Machine Learning
6. XGBoost Model Training
7. Model Evaluation
8. Revenue Forecasting
9. Customer Segmentation
10. Business Insights & Visualization

---

## 📌 Business Applications

- Customer segmentation
- Personalized marketing campaigns
- Customer retention strategies
- Revenue forecasting
- Loyalty program optimization
- Budget allocation for customer acquisition
- Identification of high-value customers

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Lifetimes
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📈 Results

- Forecasted approximately **£4.5M** in customer revenue over the next **6 months**.
- Successfully identified high-value customer segments.
- Compared probabilistic and machine learning approaches for CLV prediction.
- Generated actionable business insights for customer retention and revenue optimization.

---

## 📄 License

This project is intended for educational and portfolio purposes.
