# Results

[Back to main page](README.md)

The random forest did better than logistic regression on every measure. It got 94.0% accuracy and caught 92.5% of the phishing sites in the test set.

## Exploratory analysis

![Class balance](reports/part2/fig1_class_balance.png)

The full dataset has 6,157 legitimate sites and 4,898 phishing sites. That's close enough to even that we didn't need to rebalance it.

![Feature correlation with label](reports/part2/fig2_feature_correlation_with_label.png)

SSL final state (0.72) and URL of anchor (0.69) had the strongest relationship with whether a site was phishing. Features like pop-up windows, favicon, and iframe had almost none.

![Top features by class](reports/part2/fig3_top_features_by_class.png)

About 90% of legitimate sites had a trusted SSL certificate, while most phishing sites didn't. Every phishing site in the data had a dash in its domain name.

![Feature correlation heatmap](reports/part2/fig4_feature_correlation_heatmap.png)

Most features weren't related to each other, but a few were. Pop-up windows and favicon had a correlation of 0.94.

## Model results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.915 | 0.923 | 0.912 | 0.918 |
| Random Forest | 0.940 | 0.957 | 0.925 | 0.941 |

![Confusion matrices](reports/part3/fig5_confusion_matrices.png)

Out of 604 phishing sites in the test set, the random forest caught 559 and missed 45. It also flagged 25 legitimate sites as phishing by mistake. Logistic regression caught 551 and flagged 46 legitimate sites.

![Feature importance](reports/part3/fig6_feature_importance.png)

SSL final state and URL of anchor made up more than half of the random forest's feature importance, which matches what we saw in the exploratory charts.

## What this means
Our results support our hypothesis that weak security features and suspicious links are signs of phishing. One limitation is that the data is over ten years old. A lot of phishing sites use free SSL certificates now, so our strongest predictor might not work as well today. More details are in our [final report](BAN-315-A_Final_Report.pdf).
