## 🏠 Dragon Real Estate – ML House Price Predictor

Predicting house prices using machine learning.
This project walks through data cleaning, feature engineering, model training and testing.
It's a great beginner-friendly project to understand how ML works end-to-end.

⭐ Features

- Clean and explore a real housing dataset
- Train multiple ML models
- Compare model accuracy
- Save and reuse the best model
- Make predictions using sample inputs

## 📦 Project Structure

📁 ML Project House price prediction
│
├── Real Estates.ipynb          # Data exploration + model training
├── Model Testing.ipynb         # Model testing + predictions
├── Dragon.joblib               # Final trained Random Forest model
│
├── data.csv                    # Main dataset
├── housing_data.csv            # Supporting dataset
├── housing_name.csv            # Column names dataset
│
├── model_output.txt            # Model performance scores
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation

📊 Model Performance

| Model                    | Mean Error | Std. Deviation |
| ------------------------ | ---------- | -------------- |
| Decision Tree            | 4.51       | 0.86           |
| Linear Regression        | 5.04       | 1.08           |
| Random Forest (Best)     | 3.36       | 0.74           |

The Random Forest model performed best and was saved for final use.

## 🚀 Quick Start

Load the model and make a prediction:

```python
from joblib import load
import numpy as np

model = load('Dragon.joblib')
features = np.array([[-0.43942006, 3.12628155, -1.12165014, ...]])  # 13 features
price = model.predict(features)
```

## 📦 Requirements

- pandas
- numpy
- matplotlib
- scikit-learn
- joblib

## ⚠️ Important

- Input features must be normalized
- Model expects exactly 13 features
- Predictions work best on similar housing data