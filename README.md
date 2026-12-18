# Predicting Student Academic Performance Using Machine Learning and Business Intelligence

**Sector:** Education | **ML topic:** Classification (Pass / Fail) | **Tools:** Python, Power BI, GitHub

## Problem
Schools usually discover failing students too late. This project analyzes academic, social and behavioral factors and builds models that predict whether a student will pass or fail the final exam, so the school can support at-risk students early.

## Dataset
UCI Student Performance dataset (P. Cortez and A. Silva, 2008): https://archive.ics.uci.edu/dataset/320/student+performance
Two files (Math: 395 students, Portuguese: 649 students), 33 attributes. Target: final grade `G3` (pass mark 10 out of 20).

## Machine learning techniques
Logistic Regression, Decision Tree, Random Forest, Naive Bayes, evaluated in two scenarios (with and without the previous period grades G1 and G2).

## Repository structure
```
BI-Project/
|-- README.md
|-- requirements.txt
|-- data/                      raw CSVs (downloaded automatically) + students_clean.csv + students_scored.csv
|-- notebooks/
|   |-- 01_EDA.ipynb           Phase 2: exploration, questions, cleaning, visualization
|   |-- 02_ML_Models.ipynb     Phase 4: models, evaluation, comparison, risk scores
|-- powerbi/
|   |-- Student_Performance_Dashboard.pbix   Phase 3 (built in Power BI Desktop)
|   |-- POWERBI_GUIDE.md       step-by-step build guide + DAX measures
|-- images/                    EDA / ML charts and dashboard PNGs
|-- docs/
    |-- BI_Project_Documentation.pdf
```

## How to run
```
pip install -r requirements.txt
cd notebooks
jupyter notebook          # run 01_EDA.ipynb first, then 02_ML_Models.ipynb
```
The first notebook downloads the dataset automatically. If the download fails, place `student-mat.csv` and `student-por.csv` in `data/`.

## Team

| الاسم | Student ID |
|---|---:|
| دارين أسامة محمد | 23015001 |
| عمار وائل محمد موافي | 23012698 |
| عاطف محمد عاطف عزمي | 23011976 |
| عبدالرحمن علما عبدالرحيم | 23016217 |
| أحمد ياسر عبد الهادي | 23012952 |
| زياد محمد كمال سليم | 23016295 |
