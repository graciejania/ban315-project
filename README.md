## Executive Summary
Phishing websites pretend to be legitimate sites to trick users into revealing passwords, financial details, and other personal information. Phishing is now the most frequently reported internet crime in the United States. This project used the Phishing Websites dataset from the UCI Machine Learning Repository, which contains 11,055 websites labeled as phishing or legitimate. Each site was described by 30 features drawn from their URL structure, page content, and domain information. Our research question was: ***How accurately can website characteristics predict whether a website is legitimate or fraudulent?*** We hypothesized that websites with suspicious URLs, unusual domain names, and weaker security features would be more likely to be phishing sites. After removing 5,206 duplicate rows (47% of the data) and exploring the remaining features, we built and compared a logistic regression model and a random forest classifier on a test set. The random forest performed best, classifying websites with 94.0% accuracy and catching 92.5% of phishing sites. SSL certificate status and URL of anchor were the strongest predictors, supporting our hypothesis that weak security features and suspicious links signal phishing.

### Final Results
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Logistic Regression | 0.915 | 0.923 | 0.912 | 0.918 |
| Random Forest | 0.940 | 0.957 | 0.925 | 0.941 |

### Final Deliverables
- [Final Report](BAN-315-A_Final_Report.pdf)
- [Final Presentation](BAN-315-A_Final_Presentation.pdf)
- Code and instructions to reproduce our results: [`code/`](code/)
- [Background](background.md)
- [Methods](methods.md)
- [Results](results.md)

## Team
**Team name:** Phish and Chips

| Member | Role |
|---|---|
| Gracie Jania | Data loading and EDA charts; modelling code; results, demo, and code README |
| Kendra Andre | Project description, assessment, and schedule; EDA write-up and feature selection; paper introduction and methods; discussion, conclusion, ethics, and slides |

## Repository Structure
- `reports/` – Reports, figures, and summaries for Parts 1–4
- `data/` – Dataset files and feature descriptions
- `code/` – Project notebooks and instructions to run them
- `BAN-315-A_Final_Report.pdf` – Final research paper
- `BAN-315-A_Final_Presentation.pdf` – Final presentation slides
