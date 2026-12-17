# Part 3: Model and Research Paper Draft

This folder contains our Part 3 research paper draft, [BAN-315-A Project Part 3.pdf](BAN-315-A%20Project%20Part%203.pdf), along with our model results and figures. The code that produced these results is in `code/Part3_Model.ipynb`.

## Modeling Approach
- Removed 5,206 duplicate rows, leaving 5,849 unique websites
- Split the data into 80% training (4,679 sites) and 20% test (1,170 sites)
- Built two models: logistic regression (baseline) and random forest
- Evaluated both on the test set; phishing is treated as the positive class

## Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.915 | 0.923 | 0.912 | 0.918 |
| Random Forest | 0.940 | 0.957 | 0.925 | 0.941 |

The random forest performed best on every measure. Full results are in `model_comparison.csv`.

## Figure 5. Confusion Matrices
![Confusion matrices](fig5_confusion_matrices.png)

The random forest correctly identified 559 of 604 phishing sites in the test set and missed 45. It incorrectly flagged 25 legitimate sites as phishing.

## Figure 6. Feature Importance
![Feature importance](fig6_feature_importance.png)

SSL certificate status (0.32) and URL of anchor (0.23) were by far the most important features, consistent with our exploratory analysis and supporting our hypothesis.
