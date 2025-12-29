## Telco Customer Churn Prediction

Predicts customer churn using customer demographics, service usage, and contract attributes with a diagnosis-driven, cost-sensitive ML workflow. Models progress from linear baselines with threshold optimization to non-linear tree ensembles, with model selection guided by recall-focused evaluation, controlled experimentation, and systematic error analysis.

**Dataset:** Telco Customer Churn Dataset (IBM Sample Dataset, Kaggle)
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

**Final Model:** Balanced Random Forest Classifier (constrained depth)
**Primary Metric:** Churn Recall ≈ 0.81 @ threshold 0.5
**ROC-AUC:** ~0.84
