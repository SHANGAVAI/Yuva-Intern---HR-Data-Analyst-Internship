# 📊 HR Analytics: Employee Attrition & Performance Analysis

## 📌 Project Overview
This project delivers an end-to-end **HR Analytics pipeline** combining **Python** for data preprocessing and exploratory data analysis (EDA) with **Microsoft Power BI** for interactive dashboarding and **DAX** modeling. The objective is to identify key drivers of employee attrition, analyze workforce demographics, and evaluate compensation, tenure, and job satisfaction metrics to support data-driven retention strategies.

---

## 📂 Repository Structure
```text
├── HR_Analytics.csv                  # Raw dataset (1,480 records, 38 features)
├── cleaned_HR_Analytics.csv          # Cleaned dataset prepared for Power BI & DAX modeling (1,473 unique records)
├── HR_Analytics_Preprocessing.ipynb  # Python script for data cleaning, encoding, scaling, and correlation analysis
├── HR_Analytics_Dashboard.pbix       # Interactive Power BI dashboard with custom DAX measures
└── README.md                         # Project documentation
```

---

## 🛠️ Tech Stack & Tools
* **Programming & Data Manipulation:** Python (`Pandas`, `Scikit-Learn`)
* **Data Visualization (Python):** `Matplotlib`, `Seaborn`
* **Business Intelligence & Modeling:** Microsoft Power BI, Power Query, DAX (Data Analysis Expressions)
* **Development Environment:** Google Colab / Jupyter Notebook

---

## 🔄 End-to-End Workflow

### 1. Data Preprocessing & Cleaning (Python)
Using `HR_Analytics.csv` (1,480 rows × 38 columns), the following preprocessing pipeline was executed:
* **Missing Value Imputation:** Identified **57 missing values** in `YearsWithCurrManager` and imputed them using the **median** to preserve distribution integrity.
* **Deduplication:** Detected 7 duplicate employee records and removed duplicates based on `EmpID`, resulting in **1,473 unique employee records**.
* **Feature Engineering & Transformation (for ML/Statistical Analysis):**
  * Applied `LabelEncoder` across 12 categorical features (`EmpID`, `AgeGroup`, `Attrition`, `BusinessTravel`, `Department`, `EducationField`, `Gender`, `JobRole`, `MaritalStatus`, `SalarySlab`, `Over18`, `OverTime`).
  * Standardized continuous numerical features (`EmpID`, `DailyRate`, `EmployeeNumber`, `MonthlyIncome`, `MonthlyRate`) using `StandardScaler`.
* **Clean Export for BI:** Exported an unencoded, human-readable clean dataset (`cleaned_HR_Analytics.csv`) with duplicates removed and missing manager tenure resolved for seamless Power BI reporting.

### 2. Exploratory Data Analysis (Python)
* Segmented features into two analytical groups: **Employee Performance** (10 key indicators) and **HR Metrics** (22 key indicators).
* Generated summary statistics, mean distribution bar plots, and **Pearson correlation heatmaps** (`Seaborn`) to examine relationships between salary hikes, job involvement, overtime, tenure, and satisfaction scores.

### 3. Power BI Data Modeling & DAX Operations
Built an interactive Power BI report (`HR_Analytics_Dashboard.pbix`) featuring custom DAX measures and multi-dimensional slicing:
* **Key DAX Indicators:**
  * `Total Employees` – Distinct count of active and attrited employee records
  * `Attrition Count` – Total number of employees who left the organization (`Attrition = "Yes"`)
  * `Active Employees` – Retained workforce count (`Attrition = "No"`)
  * `Attrition Rate (%)` – Dynamic percentage ratio of attrition against total headcount
  * `Average Monthly Income`, `Average Age`, and `Average Tenure` across departments and job roles

---

## 📈 Key HR Indicators & Dimensions Analyzed
* **Workforce Demographics:** Age Groups (`18-25`, `26-35`, `36-45`, `46-55`, `55+`), Gender, Marital Status, and Education Field.
* **Organizational Structure:** Department (`Research & Development`, `Sales`, `Human Resources`), Job Role, and Job Level.
* **Compensation & Workload:** Monthly Income, Salary Slabs (`Upto 5k`, `5k-10k`, `10k-15k`, `15k+`), Percent Salary Hike, Stock Option Level, and OverTime.
* **Engagement & Tenure:** Job Satisfaction, Environment Satisfaction, Relationship Satisfaction, Work-Life Balance, Years at Company, Years in Current Role, Years Since Last Promotion, and Years With Current Manager.

---

## 🚀 How to Run This Project
1. **Python Notebook:**
   * Open `HR_Analytics_Preprocessing.ipynb` in Google Colab or Jupyter Notebook.
   * Place `HR_Analytics.csv` in the working directory and run all cells to reproduce the cleaning steps, statistical summaries, and correlation heatmaps.
2. **Power BI Dashboard:**
   * Open `HR_Analytics_Dashboard.pbix` in **Microsoft Power BI Desktop**.
   * Refresh the data source pointing to `cleaned_HR_Analytics.csv` if needed to explore interactive filters and DAX KPIs.
