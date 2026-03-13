# Personalized Fatigue Detection System

## Overview
This project builds a machine learning model to estimate a **fatigue proxy score** using behavioral signals such as typing speed, typing accuracy, error rate, and sleep duration.

Instead of predicting true fatigue, the system measures **deviation from a user's personal baseline** and converts it into an interpretable fatigue risk score.

## Features
- Typing Speed (WPM)
- Typing Accuracy
- Error Rate
- Sleep Duration

## Model
Random Forest Regressor implemented using **Scikit-learn**.

The model predicts a **fatigue score (0–100)** which is converted into risk bands:
- Low
- Medium
- High

## Workflow
1. Compute personal baseline for each participant
2. Calculate deviation features
3. Train ML regression model
4. Predict fatigue score
5. Convert score into risk band

## Tech Stack
Python  
Pandas  
Scikit-learn  
Joblib  
Jupyter Notebook

## Limitations
The model estimates a **fatigue proxy based on behavioral deviations** and does not diagnose real cognitive fatigue.