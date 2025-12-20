
# 🏗️ Construction Cost Prediction using Machine Learning & Uncertainty Modeling

A complete **end-to-end Machine Learning project** for predicting **construction assembly cost** 
using multiple regression models including **Linear Regression, Random Forest, XGBoost, and NGBoost**, 
with a **Streamlit-based interactive dashboard**.

This project not only predicts cost but also **quantifies uncertainty** using probabilistic modeling (NGBoost), 
making it suitable for **real-world engineering decision-making**.

---

## 🚀 Project Highlights

- 📊 Exploratory Data Analysis (EDA)
- 📈 Multiple ML Models Comparison
- 🔮 Probabilistic Prediction with 95% Prediction Interval
- 🧠 Feature Importance using SHAP
- 🖥️ Interactive Streamlit Web App
- 💾 Model & Scaler Persistence for Deployment

---

## 🧠 Machine Learning Models Used

| Model | Purpose |
|------|--------|
| Linear Regression | Baseline model |
| Random Forest Regressor | Non-linear ensemble |
| XGBoost Regressor | High-performance gradient boosting |
| NGBoost Regressor | Probabilistic prediction with uncertainty |

---

## 📂 Dataset Description

The dataset contains construction-related features:

| Feature | Description |
|------|------------|
| Type | Structural system type |
| Tributary Area (ft²) | Area supported by the member |
| Superimposed Load (lbs/ft²) | Applied load |
| Formwork Cost ($/ft²) | Formwork cost |
| Concrete Cost ($/ft³) | Concrete material cost |
| Total Cost ($/ft²) | **Target variable** |

---

## 📊 Model Performance (Testing Data)

| Model              | RMSE ↓ | R² ↑ |
|--------------------|--------|------|
| Linear Regression  | ~1.79  | ~0.83 |
| Random Forest      | ~0.67  | ~0.98 |
| XGBoost ⭐          | **~0.48** | **~0.99** |
| NGBoost            | ~0.93  | ~0.95 |


✔ **XGBoost** performed best for point prediction  
✔ **NGBoost** provided reliable uncertainty bounds (95% PI coverage > 98%)

---

## 🔮 Uncertainty Quantification (NGBoost)

NGBoost outputs:
- Mean prediction
- Standard deviation
- 95% Prediction Interval



Lower Bound = μ − 1.96σ
Upper Bound = μ + 1.96σ



This helps in **risk-aware cost estimation**.

---

## 🧠 Explainability with SHAP

- SHAP values used to interpret XGBoost predictions
- Identifies the most influential cost-driving features
- Visualization included in the project

---

## 🖥️ Streamlit Web Application

### Features:
- User-friendly input controls
- Real-time prediction
- XGBoost cost estimate
- NGBoost cost estimate with uncertainty interval

### Run Locally:

pip install -r requirements.txt
streamlit run app.py


---
## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* NGBoost
* SHAP
* Matplotlib, Seaborn
* Streamlit

---

## 📌 Future Enhancements

* Cloud deployment (Streamlit Cloud / AWS)
* Batch prediction via CSV upload
* Confidence interval visualization
* API integration

---

