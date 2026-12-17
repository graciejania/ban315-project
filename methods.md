# Methods

[Back to main page](README.md)

Our research question was: How accurately can website characteristics predict whether a website is legitimate or fraudulent? We expected that sites with suspicious URLs, unusual domain names, and weaker security features would be more likely to be phishing.

We did everything in Python using Google Colab, with pandas, matplotlib, seaborn, and scikit-learn. The notebooks are in the [code folder](code/), along with instructions for running them.

## Cleaning the data
There were no missing values and every value was -1, 0, or 1. However, 5,206 rows (47% of the data) were exact duplicates. We removed them before modeling so the same website couldn't end up in both the training and test data, which would make the results look better than they really are. That left 5,849 websites.

## Exploring the data
We generated four figures: the number of phishing vs. legitimate sites, how each feature correlates with the label, how the strongest features differ between the two classes, and how the features correlate with each other.

## Building the models
We split the data into 80% training (4,679 sites) and 20% testing (1,170 sites), keeping the same mix of phishing and legitimate sites in both. Then we trained two models:
- Logistic regression, as a simple baseline
- Random forest, which uses 200 decision trees that vote on each prediction

## Measuring success
We tested both models on the test set using accuracy, precision, recall, and F1-score, and made a confusion matrix for each one. We focused most on recall, since missing a phishing site is a bigger problem than accidentally flagging a real one.
