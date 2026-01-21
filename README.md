# Anomaly-Based Fraud Detection System

## 1. Project Overview
This project focuses on detecting fraudulent financial transactions using **anomaly detection and machine learning techniques**.  
Fraud detection is a real-world problem characterized by **highly imbalanced data**, where fraudulent transactions form a very small proportion of total records.

The project is developed as part of the **MSc in Data Science – Capstone Project**, with emphasis on building an end-to-end, reproducible, and industry-aligned fraud detection pipeline.

---

## 2. Problem Statement
Traditional classification models often struggle in fraud detection due to:
- Severe class imbalance
- Dynamic and evolving fraud patterns
- High cost associated with false negatives

This project addresses these challenges by:
- Leveraging anomaly detection techniques
- Applying supervised learning models where applicable
- Optimizing decision thresholds based on evaluation metrics

---

## 3. Dataset Information
The dataset used in this project is a **transaction-level financial dataset** commonly used for fraud detection research.

### Dataset Characteristics
- **Type:** Tabular transactional data  
- **Features:** Numerical variables representing anonymized transaction behavior  
- **Target Variable:** Binary indicator (Fraud / Non-Fraud)  
- **Data Nature:** Highly imbalanced  

### Dataset Source
The original dataset is publicly available at:

🔗 **Kaggle – Credit Card Fraud Detection Dataset**  
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## 4. Dataset Availability in This Repository
Due to **GitHub’s file size limitation (100 MB per file)**, the raw and processed datasets used in this project **are not included** in this repository.

This is an **intentional and industry-standard practice**, as:
- Large raw datasets are typically not version-controlled
- It avoids repository bloat and storage inefficiency
- Reproducibility is ensured through documented code and methodology

📌 **All data preprocessing, feature engineering, model training, and evaluation steps are fully reproducible using the provided notebooks.**  
📌 The dataset can be downloaded directly from the source link above.

---

## 5. Project Structure
fraud-detection-capstone/
│
├── Notebooks/
│ ├── 01_Data_Understanding.ipynb
│ ├── 02_EDA.ipynb
│ ├── 03_Feature_Engineering.ipynb
│ ├── 04_Anomaly_Detection.ipynb
│ ├── 05_Model_Training.ipynb
│ └── 06_Evaluation_Threshold.ipynb
│
├── Reports/
│ └── Capstone_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore



---

## 6. Methodology
The project follows a structured data science workflow:
1. Data understanding and initial inspection  
2. Exploratory Data Analysis (EDA)  
3. Feature engineering and transformation  
4. Anomaly detection modeling  
5. Supervised model training (where applicable)  
6. Model evaluation and threshold optimization  

---

## 7. Models and Techniques Used
### Anomaly Detection
- Isolation Forest
- Statistical threshold-based techniques

### Supervised Learning
- Logistic Regression
- Random Forest

---

## 8. Evaluation Metrics
Given the imbalanced nature of fraud datasets, the following metrics are used:
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Threshold-based trade-off analysis

---

## 9. Tools & Technologies
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **Visualization:** Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook  

---

## 10. Key Outcomes
- Developed an end-to-end fraud detection pipeline
- Applied anomaly detection for rare event identification
- Evaluated models using business-relevant metrics
- Followed industry-standard GitHub and data handling practices

---

## 11. Author
**Shahid Shaikh**  
MSc Data Science  

---

## 12. Disclaimer
This repository focuses on modeling, evaluation, and methodology.  
Raw datasets are excluded due to GitHub size constraints and best practices in data version control.
