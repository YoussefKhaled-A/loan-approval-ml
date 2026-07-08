# 🏦 Loan Approval Prediction — Machine Learning & Data Mining

An end-to-end data-mining project that predicts whether a loan application will be **approved**
from a large applicant dataset — covering the full lifecycle from raw data to trained, evaluated models.

> 🎓 Academic group project (Data Mining course, British University in Egypt). This repo highlights
> **my part — the classification pipeline** — alongside my teammates' contributions (credited below).

## The pipeline
1. **Preprocessing & cleaning** — handle missing values, encode categoricals (`LabelEncoder`), scale
   features (`StandardScaler`), and export a cleaned dataset. *(`LoanApprovalClassificationPreprocessing.ipynb`)*
2. **Classification** *(my part)* — train and compare **Random Forest, Decision Tree, K-Nearest
   Neighbours, and SVM** on the approval target, with a proper train/test split and evaluation via
   **accuracy, confusion matrix, and classification report.** *(`Mohamed230848_Youssef235039_Classification.ipynb`)*
3. **Clustering** — `KMeans` + `PCA` to find natural groupings of applicants. *(`Salma230077_Clustering.ipynb`)*
4. **Association rules / frequent patterns** — mining relationships between applicant attributes.
   *(`Omar232848_FrequentPatterns.ipynb`)*
5. **Report** — findings and model comparison. *(`LoanApprovalClassificationReport.pdf`)*

## Tech
`Python` · `pandas` · `scikit-learn` (RandomForest, DecisionTree, KNN, SVM, KMeans, PCA) · `matplotlib` / `seaborn`

## Run
```bash
pip install pandas scikit-learn matplotlib seaborn jupyter
jupyter notebook Mohamed230848_Youssef235039_Classification.ipynb
```

## Files
| file | contents |
|---|---|
| `Mohamed230848_Youssef235039_Classification.ipynb` | **My part** — classification models + evaluation |
| `LoanApprovalClassificationPreprocessing.ipynb` | data cleaning & feature engineering |
| `Salma230077_Clustering.ipynb` | KMeans clustering + PCA |
| `Omar232848_FrequentPatterns.ipynb` | association-rule mining |
| `LoanApprovalClassificationDataset*.csv` | raw + cleaned datasets |
| `LoanApprovalClassificationReport.pdf` | final report |

**Team:** Youssef Khaled (235039 — classification), Mohamed (230848), Omar (232848 — frequent patterns), Salma (230077 — clustering).

---
### About me
I'm **Youssef Khaled**, a web-scraping & data engineer — I build 400+ production scrapers that turn
websites into clean, structured data feeds. Projects like this are the other half of that work: not
just *collecting* data, but **cleaning, modelling, and drawing insight** from it. 📧 youseifkhaled200@gmail.com
