# Don't Take the Bait: A Machine Learning Approach to Predicting Phishing Websites

## Abstract
Phishing websites imitate legitimate sites to trick users into revealing passwords, financial details, and other personal information, making them one of the most common and costly forms of cybercrime. This project uses the Phishing Websites dataset compiled by Mohammad, Thabtah, and McCluskey, which contains 11,055 websites labeled as phishing or legitimate and described by 30 features drawn from each site's URL structure, page content, and domain information, such as the use of an IP address in the URL, SSL certificate status, and domain age. Our research question is: Which website characteristics are most predictive of phishing, and how accurately can a machine learning classifier identify phishing sites it has not seen before? We hypothesize that security- and reputation-based features, particularly SSL certificate status, URL anchor behavior, and web traffic, will be the strongest predictors. After exploring the data, we will build and compare a baseline logistic regression model with a decision tree or random forest classifier, evaluating each on a held-out test set using accuracy, precision, recall, and a confusion matrix. Because a missed phishing site is more harmful than a false alarm, we will pay particular attention to recall. The results will show which warning signs matter most and how reliably an automated model could help protect users.

## Team
**Team name:** Phish and Chips

| Member | Role |
|---|---|
| Gracie Jania | [Data collection & cleaning, EDA, report writing, presentation] |
| Kendra Andre | [Modeling & evaluation, code documentation, report writing, presentation] |

## Repository Structure
- `reports/` – Project deliverables for Parts 1–4
- `data/` – Dataset files or links to obtain them
- `code/` – Project notebooks and scripts
