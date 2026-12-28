# Email Campaign Effectiveness Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

## Business Objective

Predict whether an email campaign will be ignored, opened, or acknowledged. The notebook compares multi-class classification approaches to help marketing teams understand campaign outcomes and the limitations of predictive targeting.

## Dataset

- **68,353 records**
- **12 columns**
- Campaign, audience, subject, content, communication, location, and outcome fields

The documented target has substantial class imbalance: approximately 80% ignored, 16% opened, and 4% acknowledged.

## Analytical Workflow

- Data cleaning and missing-value treatment
- Exploratory and statistical analysis
- Feature engineering and encoding
- Multicollinearity review
- Class-imbalance handling
- Multi-model training and hyperparameter tuning
- Precision, recall, F1, accuracy, confusion matrix, and ROC-AUC evaluation
- Feature-importance and explainability review

## Tools and Skills

**Python, pandas, NumPy, scikit-learn, imbalanced-learn, XGBoost, SHAP, statsmodels, Matplotlib, Seaborn**

## Repository Contents

| File | Description |
|---|---|
| `Email_Campaign_Effectiveness_Prediction_End_to_End_Machine_Learning_Capstone_Project.ipynb` | Complete analysis and modelling notebook |
| `data_email_campaign.csv` | Source campaign data |
| `requirements.txt` | Python dependencies |
| `README.md` | Project documentation |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run the cells sequentially. Review the class distribution before interpreting aggregate accuracy.

## Model Evaluation

The notebook compares several classification approaches, including tuned ensemble models. Its evaluation explicitly highlights:

- Stronger performance on the majority “Ignored” class
- Lower precision and recall for minority outcomes
- Training-versus-test overfitting in more complex models
- The importance of class-aware metrics instead of accuracy alone

## Business Value

The project demonstrates how a marketing or CRM team can evaluate campaign-response models, prioritise campaign and audience signals, and identify segments that require controlled testing rather than automated targeting.

## Limitations

This is a notebook prototype, not a deployed scoring service. Model quality depends on data provenance, target definitions, class balance, and validation strategy. Minority-class performance should be improved and evaluated on a fixed holdout before operational use.

## Author

**Vishal Londhekar** — Data Analyst | Machine Learning
[LinkedIn](https://www.linkedin.com/in/vishal-londhekar) · [GitHub](https://github.com/vishal-Londhekar)
