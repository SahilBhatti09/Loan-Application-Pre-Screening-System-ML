# 🏦 Loan Application Pre-Screening System

A real-world, end-to-end Machine Learning project that simulates how banks pre-screen loan applications using **ML models + business rules**.

This project is designed to be **industry-aligned**, **resume-ready**, and easy to understand for both technical and non-technical stakeholders.

---

## 📌 Problem Statement

Banks receive thousands of loan applications daily.  
Manual screening is slow, inconsistent, and risky.

**Goal:**  
Build a system that:
- Predicts loan approval using Machine Learning
- Applies business rules to reduce risk
- Explains decisions clearly

---

## 🧠 Solution Overview

This project follows a **real ML system pipeline**, not just a model:

Raw Data → Preprocessing → Model → Business Rules → Final Decisions → Evaluation


Key highlights:
- ML handles patterns
- Business rules handle risk & compliance
- Final output is explainable and actionable

---

## 🗂 Project Structure

Loan-PreScreening-System/
│
├── data/
│ ├── raw/
│ │ └── loan_data.csv
│ └── processed/
│ └── cleaned_loan_data.csv
│
├── notebooks/
│ ├── 01_data_exploration.ipynb
│ ├── 02_preprocessing.ipynb
│ ├── 03_model_training.ipynb
│ ├── 04_business_rules.ipynb
│ └── 05_final_evaluation.ipynb
│
├── src/
│ ├── preprocessing.py
│ ├── train_model.py
│ ├── business_rules.py
│ └── explainability.py
│
├── results/
│ └── loan_decisions.csv
│
├── README.md
└── requirements.txt


---

## 📘 Notebook Breakdown

### 1️⃣ Data Exploration
- Understand raw data
- Identify missing values & data types
- Explore target distribution

### 2️⃣ Preprocessing
- Column renaming
- Handling missing values
- Encoding categorical features
- Scaling numerical features
- Train-test split
- Save clean dataset

### 3️⃣ Model Training
- Logistic Regression model
- Baseline ML evaluation
- Precision, recall, confusion matrix
- Model validation (no business logic yet)

### 4️⃣ Business Rules
Business rules override model decisions when needed:
- Low income → Reject
- High debt → Reject
- Bad credit history → Reject

This reflects **real banking systems**.

### 5️⃣ Final Evaluation
- Evaluate final decisions (model + rules)
- Classification report
- Confusion matrix
- Final approval/rejection outcomes
- Export results to CSV

---

## 🧪 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 🚀 Why This Project Matters

✔ Realistic ML workflow  
✔ Business-aligned logic  
✔ Clear separation of concerns  
✔ Explainable decisions  
✔ Resume & interview ready  

---

## 🧑‍💻 Future Improvements

- Add SHAP/LIME explainability
- Deploy as Streamlit app
- Use advanced models (XGBoost)
- Add monitoring & drift detection

## 👤 Author
Sahil Bhatti