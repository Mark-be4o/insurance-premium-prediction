# Insurance Premium Prediction

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-regression-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-regressor-337AB7)

Regression models that predict a policyholder's annual insurance premium (`annual_premium`) from demographics, lifestyle, vitals, medical history and plan details, with SHAP used to explain the best model.

> Educational project. It is not intended for real underwriting, pricing or clinical use.

## Highlights

- Compares Linear Regression, Random Forest and XGBoost in one scikit-learn pipeline (one-hot encoding plus model) on 38 features.
- Includes a schema check that stops early with a clear message if the downloaded dataset lacks the expected columns.
- Explains the best model with SHAP values.
- Reports weak results as they are: all three models explain under 20% of the variance.

## Dataset

[Medical Insurance Cost Prediction (Kaggle)](https://www.kaggle.com/datasets/mohankrishnathalla/medical-insurance-cost-prediction): 100,000 rows and 54 columns. The notebook downloads it with `kagglehub`; the data is not included in this repo. Target `annual_premium` has mean 582.32, median 463.59 and maximum 10,962.55.

## Results

Random 80/20 split (80,000 train / 20,000 test), from the saved notebook outputs:

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Linear Regression | **357.35** | **218.61** | **0.198** |
| XGBoost | 359.01 | 218.88 | 0.190 |
| Random Forest | 360.86 | 220.49 | 0.182 |

SHAP on the best model (Linear Regression) ranks `chronic_count`, `days_hospitalized_last_3yrs`, the Bronze network tier, smoker status and `age` as the most influential features.

## Limitations

- Predictive power is low: an RMSE of about 357 is large next to a median premium of 463.59, and the three models are nearly indistinguishable.
- The feature list includes utilization-style fields (`visits_last_year`, `days_hospitalized_last_3yrs`, `chronic_count`, and similar) that a brand-new applicant would only partly have, so the model is not a strict "signup-only" predictor.
- Missing `alcohol_freq` values are assumed to mean non-drinkers.
- No hyperparameter tuning or cross-validation; a single random split is used.

## Project structure

```
insurance-premium-prediction/
├── insurance_premium_prediction.ipynb
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/Mark-be4o/insurance-premium-prediction.git
cd insurance-premium-prediction
pip install -r requirements.txt
jupyter notebook
```

The notebook was run on Google Colab and writes outputs to local `models/`, `reports/` and `figures/` folders; the Google Drive copy is optional and runs only on Colab. Downloading the data with `kagglehub` may require Kaggle credentials.

## Next steps

- Remove utilization features to build a true applicant-time model and compare.
- Try a log-transformed target, cross-validation and tuned gradient boosting.
- Model the heavy right tail of premiums separately.

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
