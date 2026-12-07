# HR Analytics: Data Preprocessing & Cleaning Pipeline

A comprehensive Python data preprocessing and cleaning workflow applied to the **HR Analytics Employee Attrition Dataset** using Pandas and Scikit-Learn in Google Colab. This repository transforms raw, inconsistent HR records into a clean, standardized, machine-learning-ready dataset.

---

## 📊 Dataset Overview

* **Source File:** `HR_Analytics.csv`
* **Initial Dimensions:** `1,480 rows × 38 columns`
* **Final Dimensions:** `1,473 rows × 38 columns` (after deduplication)
* **Initial Data Types:** `25 int64`, `12 object` (categorical/text), `1 float64`
* **Final Data Types:** `100% numeric` (`int64` & `float64`) with **0 missing values** and **0 duplicate rows**

---

## 🔄 Data Preprocessing Pipeline

```text
┌───────────────────────────┐
│   1. Data Ingestion       │  Load HR_Analytics.csv (1,480 × 38)
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  2. Exploratory Audit     │  Configure max columns, inspect .info(), .shape, & .describe()
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  3. Categorical Encoding  │  LabelEncoder applied to 12 object/text columns
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  4. Feature Scaling       │  StandardScaler (Z-score) applied to 5 high-variance features
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  5. Missing Value Fix     │  Mean imputation (~4.12) for 57 nulls in YearsWithCurrManager
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  6. Deduplication         │  Identify 14 duplicate rows (7 pairs) & drop via .drop_duplicates()
└─────────────┬─────────────┘
              ▼
┌───────────────────────────┐
│  7. Clean Output Ready    │  clean_duplicates DataFrame (1,473 × 38, 0 nulls, fully numeric)
└───────────────────────────┘
```

---

## 🛠️ Step-by-Step Methodology

### 1. Environment Setup & Exploratory Data Analysis (EDA)
* **Unrestricted Column Visibility:** Configured `pd.set_option('display.max_columns', None)` to prevent horizontal truncation when inspecting all 38 features in Google Colab.
* **Structural & Statistical Profiling:** Executed `df.head(10)`, `df.info()`, `df.shape`, and `df.describe()` to evaluate feature distributions, identify text-based fields, detect constant columns (`EmployeeCount = 1`, `StandardHours = 80`), and spot scale disparities across financial metrics.

### 2. Categorical-to-Numerical Encoding
* **Technique:** Applied `sklearn.preprocessing.LabelEncoder` iteratively across all **12 categorical (`object`) columns** so machine learning algorithms can process text labels.
* **Encoded Features:** 
  * `EmpID`, `AgeGroup`, `Attrition`, `BusinessTravel`, `Department`, `EducationField`
  * `Gender`, `JobRole`, `MaritalStatus`, `SalarySlab`, `Over18`, `OverTime`

### 3. Feature Standardization (Scaling)
* **Technique:** Applied `sklearn.preprocessing.StandardScaler` ($z = \frac{x - \mu}{\sigma}$) to normalize high-magnitude numerical columns that spanned wide ranges (e.g., `MonthlyIncome` ranging from `1,009` to `19,999` and `MonthlyRate` up to `26,999`).
* **Standardized Features (5 Columns):** `EmpID`, `DailyRate`, `EmployeeNumber`, `MonthlyIncome`, and `MonthlyRate`.

### 4. Missing Value Identification & Imputation
* **Detection:** Ran `df.isnull().sum()` across the entire dataset.
* **Findings:** `37` out of `38` columns were 100% complete, while **`YearsWithCurrManager`** contained **57 missing (`NaN`) values** (`1,423` non-null entries out of `1,480`).
* **Resolution:** Imputed the missing values using the column arithmetic mean (`~4.118 years`) via `.fillna(df['YearsWithCurrManager'].mean())`, restoring 100% completeness without discarding employee records.

### 5. Duplicate Detection & Removal
* **Detection:** Isolated exact duplicate records using `df[df.duplicated(keep=False)]`, revealing **14 duplicate rows (7 exact pairs)** at indices `(210, 211)`, `(327, 328)`, `(457, 458)`, `(654, 655)`, `(952, 954)`, `(1304, 1305)`, and `(1335, 1336)`.
* **Resolution:** Removed redundant entries and rebuilt a clean sequential index using `df.drop_duplicates().reset_index(drop=True)`, yielding **1,473 unique employee records** in `clean_duplicates`.

---

## 💻 Tech Stack

* **Language:** Python 3
* **Environment:** Google Colab
* **Libraries:** `pandas`, `scikit-learn` (`LabelEncoder`, `StandardScaler`)

---

## 🚀 Future Enhancements (Next Steps)

* **Drop Zero-Variance & Identifier Columns:** Remove non-predictive features (`EmpID`, `EmployeeNumber`, `EmployeeCount`, `StandardHours`, `Over18`) prior to model training.
* **Prevent Data Leakage:** Fit `StandardScaler` exclusively on training splits (`X_train`) before transforming test splits (`X_test`).
* **Predictive Modeling:** Train classification models (e.g., Logistic Regression, Random Forest, XGBoost) to predict employee **`Attrition`**.
