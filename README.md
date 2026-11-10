# Laptop Price Predictor

## Problem statement

Laptop prices depend on many specifications at once: brand, type, RAM, storage, screen, processor and graphics. Buyers and sellers find it hard to tell whether a given configuration is priced fairly.

## Solution

A machine learning model trained on 1,303 laptop listings that predicts the price of a configuration, served through a Streamlit web app and packaged with Docker.

The notebook cleans and engineers features (touchscreen, IPS panel, pixels per inch from the resolution, CPU brand, HDD and SSD sizes, GPU brand), predicts the log of the price to handle its skew, and compares many regression models. Ensembles of Random Forest, Gradient Boosting, XGBoost and Extra Trees (voting and stacking) work best, reaching an **R² of about 0.89** on a 15% held-out set.

## Tech stack

Python, Pandas, NumPy, Scikit-learn, XGBoost, Streamlit, Docker.

## Features

- Feature engineering from raw specifications such as screen resolution, CPU and storage
- Comparison of linear, regularised, KNN, tree, SVM, boosting, voting and stacking regressors
- Interactive form for brand, type, RAM, weight, touchscreen, IPS, screen size, resolution, CPU, HDD, SSD, GPU and operating system
- Predicted price returned instantly
- Dockerfile and Procfile for container and Heroku-style deployment

## Future steps

- Retrain on recent listings, since prices change
- Show a confidence range with each prediction
- Explain which specifications drive the price
- Replace pickled objects with a versioned model registry

## Getting started

```bash
pip install -r requirements.txt
streamlit run app.py
```

Or with Docker:

```bash
docker build -t laptop-predictor .
docker run -p 8501:8501 laptop-predictor
```
