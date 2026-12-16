<p align="center"><img src="banner.svg" alt="Taxi Fare Prediction" width="100%"></p>

Predicting Chicago taxi fares from trip distance and time using Linear Regression.
I first learnt this in Google's ML Crash Course, then rebuilt it in scikit-learn to practise the full workflow.

## 🔄 Workflow
```mermaid
flowchart LR
A[Load data] --> B[Clean] --> C[Explore] --> D[Split] --> E[Train] --> F[Evaluate]
```

## 📊 Results (test set)
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline (mean) | _add_ | _add_ | _add_ |
| Linear Regression | _add_ | _add_ | _add_ |

## 📈 Graphs
**Data distributions**
![Distributions](images/1_distributions.png)

**Fare vs distance and time**
![Fare relations](images/2_fare_relations.png)

**Correlation**
<p><img src="images/3_correlation.png" width="420" alt="Correlation"></p>

**Model results**
![Model results](images/4_model_results.png)

## ▶️ Run
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vatsasiddhartha/MLStudy/blob/main/linear_regression_taxi.ipynb)

## 🧠 What I learnt
- Cleaning data before training
- Why a baseline and a test set matter
- Reading coefficients and errors

**Next:** serve the model with FastAPI.

_Dataset: City of Chicago Taxi Trips (subset provided by Google MLCC)._
