# Decoding the LinkedIn Job Market

**Salary Prediction | Machine Learning | Explainable AI | Business Analytics**

Columbia University — MS in Business Analytics

## 1. Project Overview

Analyzed 6,610 LinkedIn job postings to identify salary drivers, evaluate the predictive value of job descriptions, and investigate applicant engagement.

## 2. Data & Methodology

- Integrated 11 source tables into 6,610 postings with 28 fields.
- Extracted 42 binary skill indicators and a skill count from job descriptions.
- Applied RobustScaler, median imputation, log1p salary transformation, and VIF screening for linear models.
- Used a common salary-decile-stratified 80/20 train-test split.
- Compared 10 models, including a baseline, using five-fold cross-validation.

## 3. Exploratory Data Analysis & Skill Extraction

At least one tracked skill appeared in 76.5% of postings. Technical skills such as machine learning, AWS, Spark, and Python were associated with higher observed median salaries.

| Skills by Applicant Volume | Skills by Salary |
<img width="1180" height="312" alt="image" src="https://github.com/user-attachments/assets/e0a94f7d-8747-47ca-be8e-461f85b00d97" />


## 4. Model Development & Evaluation

Compared Linear Regression, Ridge, Lasso, SVR, MLP, Decision Tree, Random Forest, XGBoost, and LightGBM against a mean baseline.

<img width="1210" height="214" alt="image" src="https://github.com/user-attachments/assets/b0b0d06c-d7a4-4197-a06e-e3652cf645de" />

### Best Model Performance

| Metric | Structured Only | With Description Skills |
|---|---:|---:|
| RMSE | $42.7K | **$41.7K** |
| MAE | $27.1K | **$25.9K** |
| MAPE | 25.2% | **24.0%** |
| R² | 0.450 | **0.476** |

LightGBM achieved the best held-out performance. Adding description-derived skills reduced RMSE by 2.4% and MAE by 4.2%, demonstrating incremental predictive value.

Boosted trees generally outperformed linear models, suggesting the importance of nonlinear relationships and feature interactions.

## 5. Explainable AI — SHAP


- Seniority was the dominant salary predictor.
- Pay period, company follower counts, and employee counts were also important predictors.
- Customer service and Excel mentions generally marked lower-paid roles.
- Technical skills were associated with higher observed salaries.

## 6. Business Implications

- **Employers:** Benchmark advertised salaries and better understand applicant engagement.
- **Job Seekers:** Identify skills and job characteristics associated with higher compensation.
- **Recruitment Strategy:** A 10% higher advertised salary was associated with approximately 2.2% more applications and 1.5% more views after adjustment.

These findings represent associations rather than causal effects.

## 7. My Contributions

- Helped developed the salary prediction modeling pipeline.
- Trained, evaluated, and compared machine learning algorithms.
- Refined feature engineering and model interpretation.
- Coordinated project milestones and facilitated team collaboration.
- Integrated analytical findings and contributed to the final presentation and poster.

## 8. Technical Skills

Python · Pandas · NumPy · Scikit-learn · LightGBM · XGBoost · SHAP · Matplotlib · NLP · Statistical Analysis · Hyperparameter Tuning

## 9. Limitations & Future Work

- Approximately 52% of salary variation remains unexplained.
- Job titles and full-description semantics were not modeled.
- Potential temporal data leakage requires further investigation.
- Future research could incorporate text embeddings, richer NLP techniques, and time-based validation.
- SHAP attributions and observed skill–salary relationships do not establish causality.

## 10. Project Deliverables
- [Final Project Poster]
- [Project Abstract and Report]
- [Machine Learning Notebook]

## Installation

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

## Project Workflow

1. **Part A — Data Cleaning:** Integrate and preprocess the original datasets.
2. **Part B — Feature Engineering:** Extract job description skills and generate skill-related features.
3. **Part C — Model Development:** Train, evaluate, and interpret salary prediction models.
4. **Part D — Business Analysis:** Investigate applicant interest and business implications.

## Acknowledgments

Completed as a collaborative academic project for Data Analytics and Machine Learning at Columbia University.

**Data Source:** LinkedIn Job Postings — Kaggle.# linkedin-job-market-analysis
Salary prediction, skill–salary associations, and applicant interest using 6,610 LinkedIn job postings, machine learning, and SHAP.
