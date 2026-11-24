# Smoking-Health-Risk
## 1. Project Overview
This project explores a large-scale health screening dataset (`smoking_drinking_200k.csv`) to analyze the relationship between daily lifestyle habits—specifically smoking and alcohol consumption—and key biometric and clinical health indicators. 

To make the data easier to understand and visualize for non-technical stakeholders, raw numerical measurements were cleaned, transformed into clear health risk categories, and split into a relational schema for interactive reporting in Power BI.

---

## 2. Tools & Technologies
* **Python (`pandas`):** Data cleaning, outlier/column handling, feature engineering (converting raw metrics into readable health categories), and exporting normalized CSV files.
* **Microsoft Excel:** Quick inspection and validation of raw and processed CSV outputs.
* **Power BI:** Data modeling (`1:1` relationships) and interactive dashboard visualization across five distinct analytical themes.

---

## 3. Data Preparation & Feature Engineering Workflow
1. **Indexing (`RowID`):** Added a unique `RowID` starting from `1` to serve as a primary key across all tables.
2. **Column Filtering:** Removed non-essential attributes (such as `waistline`) to keep the dataset focused on core clinical and lifestyle indicators.
3. **Feature Engineering:** Converted raw biometric numbers into standardized health status categories (e.g., BMI categories, Blood Pressure levels, and clinical risk labels) and dropped the original raw columns to improve readability.
4. **Schema Normalization:** Split the processed dataset into **five 1:1 tables** linked via `RowID` so each team member can build a dedicated, focused Power BI dashboard story.

---

## 4. Dataset Structure (Data Dictionary)
All five tables share a **1:1 relationship** through `RowID`, where each `RowID` represents a single individual record:

| Table Name | Description | Key Contents |
| :--- | :--- | :--- |
| **`demographics.csv`** | Basic personal and physical profile of each individual. | `RowID`, Sex, Age / Age Group, Height, Weight, and derived `BMI` health category. |
| **`lifestyle.csv`** | Daily behavioral habits and risk factors. | `RowID`, Smoking status/category, Alcohol consumption status/category. |
| **`cardiometabolic.csv`** | Heart, blood pressure, and metabolic health indicators. | `RowID`, Blood Pressure (`BP`) category, Fasting Blood Sugar, and Cholesterol / Lipid status. |
| **`organ_health.csv`** | Laboratory biomarkers reflecting vital organ function. | `RowID`, Liver enzyme indicators and Kidney function markers (`creatinine` / status). |
| **`other_health.csv`** | Additional general screening and sensory measurements. | `RowID`, Hemoglobin status, Vision, Hearing, and other supplementary health checks. |

---

## 5. Power BI Data Modeling & Visualization
* **Data Model:** Imported all five CSV tables into Power BI and linked them via `RowID` using `1:1` relationships for seamless cross-filtering.
* **Dashboard Stories:** Divided into five dedicated report sections matching the five tables above, featuring:
  * **KPI Cards:** High-level counts and percentages of health risk categories.
  * **Bar & Column Charts:** Comparisons of cardiometabolic and organ health indicators across smoking and drinking groups.
  * **Donut / Pie Charts:** Demographic and lifestyle distribution breakdowns.
  * **Interactive Slicers:** Dynamic filtering by gender, age group, and lifestyle habits.
