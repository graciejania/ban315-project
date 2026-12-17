# Part 2: Data Collection, Cleaning, and Exploratory Data Analysis

This folder contains our Part 2 report, [BAN-315-A Project Part 2.pdf](BAN-315-A%20Project%20Part%202.pdf), along with the figures from our exploratory data analysis. The code that produced these figures is in `code/Part2_EDA.ipynb`.

## Data Quality
- 11,055 websites, 30 features, and 1 label (`Result`)
- No missing values; every value is -1, 0, or 1
- 5,206 rows (47%) are exact duplicates of other rows

## Figure 1. Class Balance
![Class balance](fig1_class_balance.png)

The dataset contains 6,157 legitimate sites (56%) and 4,898 phishing sites (44%), which is balanced enough to model without resampling.

## Figure 2. Correlation of Each Feature with the Label
![Feature correlation with label](fig2_feature_correlation_with_label.png)

SSL certificate status (0.72) and URL of anchor (0.69) are by far the strongest predictors, followed by prefix/suffix in the domain (0.35) and web traffic (0.35).

## Figure 3. Distribution of the Strongest Features by Class
![Top features by class](fig3_top_features_by_class.png)

For the nine strongest features, phishing and legitimate sites show clearly different patterns. For example, most legitimate sites have a trusted SSL certificate, while most phishing sites do not.

## Figure 4. Correlation Between Features
![Feature correlation heatmap](fig4_feature_correlation_heatmap.png)

Several features are highly correlated with each other (for example, pop-up windows and favicon, r = 0.94) while barely relating to the label, making them candidates for removal.
