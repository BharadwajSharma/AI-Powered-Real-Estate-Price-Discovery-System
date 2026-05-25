# Real Estate Price Discovery

This project builds a machine learning pipeline to estimate fair real estate prices for properties in Pune, India. The goal is not only to predict property prices but also to generate fair price ranges, identify overpriced or underpriced listings, and create a simple moderation workflow for real-world usage.

The project focuses on:
- Data cleaning and preprocessing
- Feature engineering
- Machine learning model training
- Model evaluation
- Price uncertainty estimation
- Business-friendly outputs

---

## Dataset

The dataset contains around 200 Pune real estate listings with features such as:
- Property type
- Sub-area/location
- Area in sq.ft.
- Number of BHKs
- Amenities
- Builder/company details
- Property price

---

## What We Did

### 1. Data Cleaning
- Removed invalid and missing values
- Converted area ranges into usable numeric values
- Normalized location names
- Extracted BHK counts
- Created amenity scores
- Reduced target skewness using log transformation

### 2. Feature Engineering
- Frequency encoding for categorical features
- Target encoding for location and builder information
- Interaction features such as:
  - area × bhk
  - amenity × area
- Created location tiers

### 3. Model Training
Tested multiple machine learning models including:
- Ridge Regression
- Gradient Boosting Regressor
- Baseline pricing methods

Final selected model:
- GradientBoostingRegressor

---

## Model Performance

Final model achieved:
- RMSE: 27.64 Lakhs
- MAE: 11.27 Lakhs
- R² Score: 0.709

The model performed significantly better than simple baseline pricing methods.

---

## Uncertainty Estimation

Instead of giving only one predicted value, the system also generates:
- Fair price range
- Confidence intervals
- Overpriced / Underpriced labels

This makes the model more useful for practical real estate pricing workflows.

---

## Output Example

The system returns:
- Predicted fair value
- Fair price range
- Fairness label
- Confidence tier
- Review recommendation

---

## Tech Stack

- Python
- pandas
- numpy
- scikit-learn
- matplotlib
- catboost
- shap
- jupyter notebook
