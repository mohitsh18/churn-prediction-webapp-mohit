# Customer Churn Prediction Web App

An end-to-end machine learning project that predicts customer churn and presents business insights through a multi-page Streamlit application.

## Live Demo

[Open Streamlit App](https://churn-prediction-webapp-gjcx3jqthea2zauf7vznfw.streamlit.app/)

## Why This Project

Customer churn directly impacts recurring revenue. This app helps teams:

- Predict whether a customer is likely to churn
- Understand key churn drivers
- Take proactive retention actions

## Features

- Real-time churn prediction from user inputs
- Churn probability output with business-friendly messaging
- Insights dashboard for churn trends and customer behavior
- Lightweight model deployment using Streamlit

## Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Streamlit

## Project Structure

```text
churn/
├── Prediction.py
├── Churn.csv
├── model.pkl
├── scaler.pkl
├── requirements.txt
└── pages/
    └── Insights Dashboard.py
```

## Model Summary

- Algorithm: Logistic Regression
- Imbalance handling: `class_weight="balanced"`
- Decision threshold tuned from `0.5` to `0.4` to improve churn recall

## Reported Performance

- Accuracy: ~75-82%
- Recall (churn class): ~88%
- Optimization focus: maximizing churn detection for retention workflows

## Run Locally

```bash
git clone <YOUR_REPO_URL>
cd churn
pip install -r requirements.txt
streamlit run Prediction.py
```

## Future Improvements

- Add stronger models (Random Forest, XGBoost)
- Include explainability (SHAP)
- Add model monitoring and drift tracking
- Improve dashboard storytelling and actionable insights

## Author

Maintained by [mohitsh18](https://github.com/mohitsh18)
