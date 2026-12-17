# Background

[Back to main page](README.md)

## Phishing
Phishing websites are fake sites made to look like real ones, like a bank or email login page. People usually end up on them by clicking a link in an email or text, and then they enter their password or financial information without realizing the site is fake.

Phishing was the most reported internet crime in the U.S. in 2025, with 191,561 complaints to the FBI ([FBI 2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf)). Blacklists of known phishing sites can't keep up with how quickly new ones are made, so we wanted to see if a model could predict phishing based on what a website looks like.

## Terms
- SSL certificate: what lets a website use a secure HTTPS connection. Legitimate sites usually have a trusted one.
- URL of anchor: how many of a page's links go to other websites. Fake pages often copy links from the real site, so a lot of them point somewhere else.
- Prefix/suffix: a dash in the domain name, like paypal-secure.com.
- Recall: out of all the actual phishing sites, how many the model caught.

## Dataset
We used the [Phishing Websites dataset](https://doi.org/10.24432/C51W2X) from the UCI Machine Learning Repository (Mohammad & McCluskey, 2012). It has 11,055 websites, each labeled phishing or legitimate, and 30 features about the site's URL, page content, and domain. Each feature is coded as 1 (legitimate), 0 (suspicious), or -1 (phishing). The authors' descriptions of each feature are in the [data folder](data/).

## Related research
- [Mohammad, Thabtah & McCluskey (2014)](https://doi.org/10.1049/iet-ifs.2013.0202) created this dataset and studied which features separate phishing sites from real ones.
- [Sahingoz et al. (2019)](https://doi.org/10.1016/j.eswa.2018.09.029) tested seven machine learning models for detecting phishing URLs. Random forest did the best.
- [Alenezi & Alenezi (2026)](https://www.mdpi.com/2078-2489/17/5/401) compared random forest, SVM, decision tree, and logistic regression for phishing detection. Random forest also did the best.
