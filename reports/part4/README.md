# Part 4: Final Model, Research Paper, and Presentation

This folder contains our final research paper, [BAN-315-A Project Part 4.pdf](BAN-315-A%20Project%20Part%204.pdf). As required, copies of the final report and presentation slides are also stored in the top folder of the repository.

## Final Deliverables
| Deliverable | Location |
|---|---|
| Final research paper | `BAN-315-A_Final_Report.pdf` (top folder) |
| Final presentation slides | `BAN-315-A_Final_Presentation.pdf` (top folder) |
| Project layers and work plan | Appendix A of the final report: lists each layer, its tasks, who led each part, and its completion status |
| Executive summary | Main `README.md` (repository home page) |
| Project code | `code/Part2_EDA.ipynb` and `code/Part3_Model.ipynb` |
| Instructions to run the code | `code/readme.txt` |

## Final Results
After removing 5,206 duplicate rows, we trained two models on 4,679 websites and tested them on 1,170 websites they had not seen.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Logistic Regression | 0.915 | 0.923 | 0.912 | 0.918 |
| Random Forest | 0.940 | 0.957 | 0.925 | 0.941 |

The random forest performed best on every measure. SSL certificate status and URL of anchor were the strongest predictors of phishing.
