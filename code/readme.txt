PREDICTING PHISHING WEBSITES USING MACHINE LEARNING
Code Instructions
Kendra Andre & Gracie Jania - BAN-315-A

FILES
- Part2_EDA.ipynb     Data quality checks and exploratory data analysis (Figures 1-4)
- Part3_Model.ipynb   Model training and evaluation (Figures 5-6, model comparison table)
- Data: data/phishing_websites.csv

REQUIREMENTS
- A Google account (to run the notebooks in Google Colab), OR
- Python 3.9 or later with these packages:
    pandas, matplotlib, seaborn, scikit-learn
  Install with: pip install pandas matplotlib seaborn scikit-learn
- Colab already includes all required packages.

HOW TO RUN (GOOGLE COLAB - RECOMMENDED)
1. Download Part2_EDA.ipynb and Part3_Model.ipynb from the code folder,
   and phishing_websites.csv from the data folder.
2. Go to colab.research.google.com and choose File > Upload notebook.
   Select Part2_EDA.ipynb.
3. Click the folder icon on the left sidebar and upload phishing_websites.csv.
4. Choose Runtime > Run all. Charts appear below each cell and are saved
   to a "figures" folder. The last cell downloads them as a zip file.
5. Repeat steps 2-4 with Part3_Model.ipynb.

NOTES
- Colab deletes uploaded files when a session ends. If you reopen a notebook
  later, upload phishing_websites.csv again and choose Runtime > Run all.
- Part3_Model.ipynb removes duplicate rows before modeling
  (DROP_DUPLICATES = True in Cell 2). Results are reproducible because
  random_state = 42 is used for the train/test split and the random forest.

EXPECTED RESULTS (Part3_Model.ipynb, test set of 1,170 websites)
                        Accuracy  Precision  Recall   F1
  Logistic Regression    0.915     0.923     0.912   0.918
  Random Forest          0.940     0.957     0.925   0.941
