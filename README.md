# 📊 HR Analytics & Employee Performance Analysis

An end-to-end data preprocessing, exploratory analysis, correlation mapping, and metric visualization pipeline built in Python to clean an HR dataset (`1,480 × 38`), resolve missing values and duplicate records, and evaluate core **Employee Performance** and **HR Metrics**.

---

## 📌 Key Project Indicators

| Metric / Indicator | Value | Details |
| :--- | :--- | :--- |
| **Raw Dataset Dimensions** | `1,480` rows × `38` columns | `25` integer, `12` object (text), and `1` float column |
| **Cleaned Dataset Dimensions** | `1,470` rows × `38` columns | `100%` complete with `0` missing values and `0` duplicate `EmpID` records |
| **Categorical Features Encoded** | `12` columns | Converted via `LabelEncoder` for numerical analysis and modeling |
| **Numerical Features Scaled** | `5` columns | Normalized via `StandardScaler` ($\mu = 0, \sigma = 1$) |
| **Missing Values Resolved** | `57` null entries | Imputed in `YearsWithCurrManager` using the column median (`3.0`) |
| **Duplicate Records Removed** | `10` rows total | `7` exact duplicate row pairs removed (`1,473` rows), followed by `3` additional duplicate `EmpID` records (`1,470` unique employees) |
| **Employee Performance Subset** | `10` features | Overall mean index (`tot_Emp_performance`): **`3.4992`** (Top driver: `PercentSalaryHike` at `15.21%`) |
| **HR Metrics Subset** | `22` features | Overall mean index (`tot_HR_Metrics`): **`5.3774`** (Top drivers: `Age` at `36.92 yrs`, `PercentSalaryHike` at `15.21%`, `TotalWorkingYears` at `11.28 yrs`) |

---

## 🛠️ Step-by-Step Methodology

### 1. Environment Setup & Exploratory Data Analysis (EDA)
* **Unrestricted Column Visibility:** Configured `pd.set_option('display.max_columns', None)` to inspect all 38 features without horizontal truncation in Google Colab.
* **Data Profiling:** Executed `df.head(10)`, `df.info()`, `df.shape`, and `df.describe()` on `HR_Analytics.csv` to audit feature distributions, identify zero-variance columns (`EmployeeCount = 1`, `StandardHours = 80`), and detect wide scale disparities (e.g., `MonthlyIncome` ranging from `1,009` to `19,999` vs. rating scales of `1–4`).

### 2. Categorical-to-Numerical Encoding
* **Technique:** Applied `sklearn.preprocessing.LabelEncoder` iteratively across all **12 categorical (`object`) columns** to enable quantitative aggregation and machine learning compatibility:
  * `EmpID`, `AgeGroup`, `Attrition`, `BusinessTravel`, `Department`, `EducationField`
  * `Gender`, `JobRole`, `MaritalStatus`, `SalarySlab`, `Over18`, `OverTime`

### 3. Feature Standardization (Scaling)
* **Technique:** Applied `sklearn.preprocessing.StandardScaler` ($z = \frac{x - \mu}{\sigma}$) to normalize continuous and high-cardinality identifier columns spanning wide numerical ranges:
  * **Standardized Features (5 Columns):** `EmpID`, `DailyRate`, `EmployeeNumber`, `MonthlyIncome`, and `MonthlyRate`.

### 4. Missing Value Identification & Imputation
* **Audit:** Verified null counts across all 38 columns using `df.isnull().sum()`.
* **Finding:** `37` columns contained zero missing values, while **`YearsWithCurrManager`** had **57 missing (`NaN`) values** (`1,423` non-null entries).
* **Resolution:** Imputed all missing entries using the column median (`3.0`) via `.fillna(df['YearsWithCurrManager'].median())`, preserving full dataset sample size without introducing outlier skew.

### 5. Duplicate Detection & Removal
* **Exact Row Deduplication:** Identified **14 exact duplicate rows (7 duplicate pairs)** at indices `(210, 211)`, `(327, 328)`, `(457, 458)`, `(654, 655)`, `(952, 954)`, `(1304, 1305)`, and `(1335, 1336)` using `df[df.duplicated(keep=False)]`, producing `clean_duplicates` (`1,473 × 38`).
* **Primary Key (`EmpID`) Deduplication:** Executed `df.drop_duplicates(subset=['EmpID'], keep='first').reset_index(drop=True)` to enforce one unique record per employee, resulting in **`1,470` unique employee records**.

### 6. Feature Grouping, Aggregation & Visual Analytics
* **Employee Performance Evaluation (`Employee_performance`):**
  * Selected **10 performance indicators**: `PercentSalaryHike`, `JobInvolvement`, `TrainingTimesLastYear`, `OverTime`, `YearsInCurrentRole`, `YearsSinceLastPromotion`, `JobLevel`, `MonthlyIncome`, `JobSatisfaction`, and `WorkLifeBalance`.
  * Computed feature-level means (`Emp_performance`) and overall composite score (`tot_Emp_performance = 3.4992`), summarized in a `Performance Rate` table, and visualized via a Seaborn bar plot (`"Employee Performance"`) and correlation heatmap (`"Employee Performance Correlation"`).
* **HR Metrics Evaluation (`HR_metrics`):**
  * Selected **22 organizational indicators**: `OverTime`, `BusinessTravel`, `WorkLifeBalance`, `DistanceFromHome`, `MonthlyIncome`, `StockOptionLevel`, `PercentSalaryHike`, `TotalWorkingYears`, `YearsAtCompany`, `YearsInCurrentRole`, `YearsWithCurrManager`, `YearsSinceLastPromotion`, `NumCompaniesWorked`, `JobSatisfaction`, `EnvironmentSatisfaction`, `RelationshipSatisfaction`, `JobInvolvement`, `Age`, `MaritalStatus`, `Department`, `JobRole`, and `EducationField`.
  * Computed feature-level means (`HR_Metrics`) and overall composite score (`tot_HR_Metrics = 5.3774`), summarized in a `Metrics Rate` table, and visualized via a wide Seaborn bar plot (`"HR Metrics View"`) and correlation heatmap (`"HR Metrics Correlation"`).
* **Cross-Correlation Analysis:** Built a `10 × 22` cross-correlation matrix (`cross_corr`) comparing `Employee_performance` against `HR_metrics` and rendered a joint heatmap (`"Correlation between Employee Performance and HR Metrics"`) to highlight interdependencies across compensation, tenure, satisfaction, and workload.

---

## 📈 Key Statistical Highlights (Post-Cleaning, $N = 1,470$)

| Feature | Mean Value | Interpretation |
| :--- | :--- | :--- |
| **`Age`** | `36.92` | Average workforce age is ~37 years |
| **`PercentSalaryHike`** | `15.21%` | Average annual salary increment across employees |
| **`TotalWorkingYears`** | `11.28` | Average total career experience |
| **`DistanceFromHome`** | `9.19` | Average commute distance |
| **`YearsAtCompany`** | `7.01` | Average organizational tenure |
| **`YearsInCurrentRole`** | `4.23` | Average time spent in current position |
| **`YearsWithCurrManager`** | `4.08` | Average reporting duration with current manager |
| **`TrainingTimesLastYear`** | `2.80` | Average training sessions attended per employee |
| **`WorkLifeBalance`** | `2.76` | Mean rating on a `1–4` scale |
| **`JobInvolvement`** | `2.73` | Mean rating on a `1–4` scale |
| **`JobSatisfaction`** | `2.73` | Mean rating on a `1–4` scale |
| **`EnvironmentSatisfaction`** | `2.72` | Mean rating on a `1–4` scale |
| **`RelationshipSatisfaction`** | `2.71` | Mean rating on a `1–4` scale |
| **`YearsSinceLastPromotion`** | `2.19` | Average years elapsed since last promotion |
| **`OverTime`** | `0.283` | ~28.3% of employees work overtime |

---

## 💻 Tech Stack

* **Language:** Python 3
* **Environment:** Google Colab (GPU T4 runtime)
* **Data Manipulation:** `pandas`
* **Preprocessing:** `scikit-learn` (`LabelEncoder`, `StandardScaler`)
* **Data Visualization:** `matplotlib`, `seaborn`

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```
2. **Install required dependencies:**
   ```bash
   pip install pandas scikit-learn matplotlib seaborn
   ```
3. **Run the notebook:**
   * Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook**.
   * Place `HR_Analytics.csv` in `/content/HR_Analytics.csv` (or update the file path in cell 2).
   * Run all cells sequentially to reproduce the cleaned dataset, summary tables, bar charts, and correlation heatmaps.

---

## 🔮 Future Enhancements

* **Drop Zero-Variance & Identifier Columns:** Exclude constant or ID columns (`EmpID`, `EmployeeNumber`, `EmployeeCount`, `StandardHours`, `Over18`) before training predictive models.
* **Leak-Safe Train/Test Preprocessing:** Fit `StandardScaler` exclusively on training splits (`X_train`) before transforming validation/test splits (`X_test`).
* **Predictive Attrition Modeling:** Train and evaluate classification models (Logistic Regression, Random Forest, XGBoost) targeting **`Attrition`** to quantify key retention drivers.
