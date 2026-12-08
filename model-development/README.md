# Model Development & Evaluation

Part C: Salary prediction using structured and description-derived features.

- Applied median imputation, RobustScaler, log1p salary transformation, and VIF screening for linear models.
- Compared 10 models, including a baseline, using five-fold cross-validation and GridSearchCV.
- Evaluated the incremental predictive value of job description skills using a common holdout dataset.
- Identified LightGBM as the best-performing model, achieving RMSE of $41.7K, MAE of $25.9K, MAPE of 24.0%, and R² of 0.476.
- Applied SHAP to interpret model predictions and identify key salary drivers.
