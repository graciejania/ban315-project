## Abstract
Phishing websites imitate legitimate sites to trick users into revealing passwords, financial details, and other personal information, and phishing is now the most frequently reported internet crime in the United States. This project used the Phishing Websites dataset from the UCI Machine Learning Repository, which contains 11,055 websites labeled as phishing or legitimate and described by 30 features drawn from each site's URL structure, page content, and domain information. Our research question was: *How accurately can website characteristics predict whether a website is legitimate or fraudulent?* We hypothesized that websites with suspicious URLs, unusual domain names, and weaker security features would be more likely to be phishing sites. After removing 5,206 duplicate rows (47% of the data) and exploring the remaining features, we built and compared a logistic regression model and a random forest classifier on a held-out test set. The random forest performed best, classifying websites with 94.0% accuracy and catching 92.5% of phishing sites. SSL certificate status and URL of anchor were the strongest predictors, supporting our hypothesis that weak security features and suspicious links signal phishing.

## Team
**Team name:** Phish and Chips

| Member | Role |
|---|---|
| Gracie Jania | Data loading and cleaning, EDA charts, modeling code, results, code documentation, demo, presentation slides |
| Kendra Andre | Project assessment and schedule, EDA write-up and feature selection, research paper, discussion and conclusion, presentation slides |
