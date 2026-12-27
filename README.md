# 🧹 Data Cleanser – Patient Health Records

## 📌 Project Overview

The **Data Cleanser – Patient Health Records** project focuses on Data Preprocessing and Feature Engineering using Python.

The main objective of this project is to clean a healthcare dataset by handling missing values and detecting and treating outliers.

Different imputation strategies and outlier handling techniques are applied to improve dataset quality and prepare it for further machine learning tasks.
 
---

## 🎯 Project Objectives

- Identify and analyze missing values.
- Apply different missing value imputation techniques.
- Detect outliers in numerical columns.
- Apply suitable outlier treatment methods.
- Compare dataset shape and statistical summary before and after outlier treatment.
- Prepare a final cleaned dataset for machine learning tasks.

---

## 📂 Dataset Description

The project uses a Patient Health Records dataset containing demographic details, medical attributes, and a target variable.

| Column Name | Description |
|---|---|
| patient_id | Unique patient identifier |
| age | Age of the patient |
| gender | Gender of the patient |
| region | Region of residence |
| bmi | Body Mass Index |
| blood_pressure | Blood pressure |
| cholesterol | Cholesterol level |
| glucose | Fasting glucose level |
| disease_risk | Disease risk (0 = Low, 1 = High) |

---

## 🛠️ Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

---

## 📊 Project Workflow

### Part A: Handling Missing Values

Missing values were analyzed and handled using the following techniques:

**1. Simple Imputer – Numerical**
- Replaced missing BMI values using Median Imputation.

**2. Simple Imputer – Categorical**
- Replaced missing Region values using the most frequent category.

**3. Most Frequent Imputation**
- Replaced missing Gender values using the most common category.

**4. Missing Indicator + Random Sample Imputation**
- Created binary indicator columns for missing values.
- Used random sampling to fill missing entries.

**5. KNN Imputer**
- Applied K-Nearest Neighbors imputation to numerical columns.

**6. MICE Algorithm**
- Applied Iterative Imputer to estimate missing numerical values.

### Part B: Handling Outliers

Outliers were detected and treated using the following techniques:

**1. Z-Score Method**
- Identified extreme Cholesterol and Glucose values.
- Used an absolute Z-score threshold greater than 3.

**2. IQR Method**
- Identified unusual BMI values using the Interquartile Range.
- Calculated Q1, Q2, Q3, lower bound, and upper bound.

**3. Percentile Method**
- Capped values below the 1st percentile and above the 99th percentile.

**4. Winsorization**
- Capped extreme numerical values instead of deleting records.
- Preserved the dataset structure.

### Part C: Final Clean Dataset

- Prepared the final cleaned dataset.
- Checked missing values after treatment.
- Compared dataset shape before and after outlier treatment.
- Compared statistical summaries.
- Preserved the `disease_risk` target variable.

---

## 📈 Results and Analysis

### Missing Values Analysis

Missing values were identified in the following columns:

- Age
- Gender
- Region
- BMI
- Cholesterol
- Glucose

Different imputation techniques were applied and compared.

### Outlier Detection Results

The Z-score method identified:

- Cholesterol: 3 outliers
- Glucose: 2 outliers

The IQR method was used to identify unusual BMI values.

Percentile Capping and Winsorization were applied to control extreme values.

### Before vs After Comparison

The dataset shape and statistical summary were compared before and after outlier treatment.

Winsorization preserved the number of rows while limiting extreme values.

---

## ▶️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Data Cleanser.ipynb`.

**Step 5:** Update the dataset file path according to your system.

**Step 6:** Run all cells sequentially.

---

## 📝 Conclusion

The Data Cleanser project demonstrates the importance of data preprocessing in healthcare data analysis.

Different missing value imputation techniques were applied and compared. Outliers were detected using Z-score, IQR, and Percentile methods.

Winsorization was used to control extreme values while preserving dataset records.

Overall, the project improved the consistency and usability of the dataset and prepared it for further machine learning tasks.

---