# Project Name

**Smoking-Health-Risk**: Exploring how smoking, alcohol, gender, weight and sex relate to health risk in a 200,000-person health screening dataset.

---

## Project Idea

We analyze a large health screening dataset (`smoking_drinking_200k.csv`, 200,000 rows and 24 columns) to understand how smoking and alcohol relate to key biometric and clinical indicators, and whether those habits explain health risk better than other factors such as age, weight and sex.

The raw measurements were cleaned, converted into clear health risk categories, split into a relational schema, and presented in an interactive Power BI dashboard that non-medical audiences can read.

**Main question:** Are smoking and alcohol the main drivers of health risk in this population, or do other factors explain more?

**Short answer:** Not by themselves. Age, weight and sex explain blood pressure and glucose risk more than smoking and alcohol do. The clearest habit-related signal appears in the liver markers, especially in men and in combination with alcohol. See [Key Findings](#key-findings).

**Tools:** Python (pandas, numpy), Microsoft Excel, Power BI.

---

## Team Members

| # | Name |
|---|---|
| 1 | Sondos Mostafa |
| 2 | Mona Elsayed |
| 3 | Sarah Yasser |
| 4 | Jumana Mohamed |
| 5 | Mariam Mohamed |
| 6 | Maya Ashraf |

---

## Work Plan

| Phase | Tasks | Output |
|---|---|---|
| 1. Understand the data | Review the raw dataset, define the question and scope | Project idea and question |
| 2. Data cleaning | Check duplicates, nulls and anomalous codes (9.9 in sight, 999 in waistline and GGT), trim text, review distributions | Clean data, 199,999 rows |
| 3. Feature engineering | Create `RowID`, convert measurements into health categories, split into 5 tables | 5 cleaned CSV tables (`grad.py`) |
| 4. Data modeling | Import the tables into Power BI, link them by `RowID` (1:1), write DAX measures | Data model |
| 5. Dashboard | Build 5 report pages with KPIs, charts and slicers | `.pbix` report |
| 6. Analysis and storytelling | Compare groups, check age and sex effects, write the insights | Key findings |
| 7. Documentation and presentation | README, data dictionary, final presentation and discussion | This repository |

_Add dates or week numbers if your instructor asked for them._

---

## Roles & Responsibilities

| Role | Responsibility | Member(s) |
|---|---|---|
| Data understanding and problem definition | Define the dataset, the main question and the scope | _Name here_ |
| Data cleaning and modeling | Python cleaning and feature engineering (`grad.py`), table split, Power BI data model | _Name here_ |
| Cardiometabolic analysis | Overview and Cardiometabolic Risk Analysis pages | _Name here_ |
| Interpretation | Obesity and Liver & Kidney Health pages, comparisons by age, weight and sex | _Name here_ |
| Conclusions and documentation | Other Health Effects page, key findings, limitations, README | _Name here_ |

_Fill in who did each part. With six members, some roles can have more than one person._

---

## KPIs

Indicators shown on the dashboard (based on 199,999 individuals):

| KPI | Value |
|---|---|
| Total patients | 199,999 |
| Current smokers | 21.6% |
| Overweight and obesity (BMI 25 and above) | 33.8% |
| Obesity (BMI 30 and above) | 4.7% |
| High or critical blood pressure | 36.2% |
| Abnormal glucose (prediabetes and diabetes range) | 37.5% |
| High-risk lipids | 30.2% |
| Healthy liver | 78.9% |
| High liver stress | 3.5% |
| Kidney risk (proteinuria) | 2.6% |
| Anemia | 9.0% |
| Reduced vision | 57.8% |
| Hearing issues | 4.6% |

**Data quality indicators:** 1 duplicate row removed, 635 and 624 sight codes (9.9) handled, 12 waistline codes and 48 GGT codes (999) handled.

---

## Instructor

_Instructor name here_

---

## Project Files

| File | Description |
|---|---|
| `smoking_drinking_200k.csv` | Raw dataset (200,000 rows, 24 columns) |
| `grad.py` | Cleaning, transformation and export script |
| `demographics.csv` | Gender, age group, BMI category, central obesity |
| `lifestyle.csv` | Smoking status, drinking status, combined lifestyle group |
| `cardiometabolic.csv` | Blood pressure, glucose and lipid categories |
| `organ_health.csv` | Liver status, kidney status, urine protein |
| `other_health.csv` | Vision, hearing, anemia |
| `Smoking_Health_Risk.pbix` | Power BI report (5 pages) |
| `README.md` | Project documentation |

**To reproduce:** place the raw CSV next to `grad.py`, run it to regenerate the five tables, then open the `.pbix` and refresh the data source paths.

---

# Technical Documentation

## Data Preparation Workflow

1. **Quality checks.** No missing values in the raw file, but several values were codes, not real measurements:
   - **Duplicates:** 1 fully duplicated row removed (200,000 to 199,999 rows).
   - **Sight = 9.9** (not measurable): 635 values (left eye), 624 (right eye). The status was captured first (`Severe / Unmeasurable`), then the value was set to NaN.
   - **Waistline = 999:** 12 values set to NaN.
   - **gamma-GTP = 999:** 48 values set to NaN.
   - Text columns were trimmed, and the percentiles of the main numeric columns were reviewed. Other extreme values were kept because the categorical grouping limits their influence.
2. **Indexing.** A unique `RowID` from 1 to 199,999 serves as the primary key across all tables.
3. **Feature engineering.** Raw numeric measurements were converted into standardized health categories, and the raw columns were dropped from the exported tables. `waistline` was used to derive `Central_Obesity_Status`.
4. **Schema normalization.** The data was split into five 1:1 tables linked by `RowID`. The split is by subject area for organization, not a technical requirement.

## Data Dictionary

All five tables have 199,999 rows and a 1:1 relationship through `RowID`.

| Table | Columns | Description |
|---|---|---|
| `demographics.csv` | `RowID`, `Gender`, `Age_Group`, `BMI_Category`, `Central_Obesity_Status` | Sex, age band, weight category, waist-based central obesity |
| `lifestyle.csv` | `RowID`, `Smoking_Status`, `Drinking_Status`, `Lifestyle_Risk_Group` | Smoking (never / former / current), drinking (yes / no), combined group |
| `cardiometabolic.csv` | `RowID`, `BP_Category`, `Glucose_Status`, `Lipid_Status` | Blood pressure, glucose and lipid risk categories |
| `organ_health.csv` | `RowID`, `Liver_Health_Status`, `Kidney_Health_Status`, `Urine_Protein_Status` | Liver enzyme status, kidney status based on urine protein |
| `other_health.csv` | `RowID`, `Vision_Status`, `Left_Hearing`, `Right_Hearing`, `Hearing_Status`, `Anemia_Status` | Vision, hearing, hemoglobin-based anemia status |

## Category Definitions

The thresholds are screening-oriented, designed for early warning, not diagnosis.

| Indicator | Categories and rules |
|---|---|
| Age group | Young Adults 20-34, Early Middle Age 35-49, Late Middle Age 50-64, Seniors 65+ |
| BMI | Underweight < 18.5, Normal 18.5-24.9, Overweight 25-29.9, Obesity Class I 30-34.9, Obesity Class II+ >= 35 |
| Central obesity | Waistline >= 90 cm (men) or >= 85 cm (women) |
| Lifestyle risk group | Both (current smoker and drinker), Smoking Only, Drinking Only, Low / Non-Active Risk (not a current smoker and not a drinker; includes former smokers) |
| Blood pressure | Critical: SBP > 180 or DBP > 120. High: SBP >= 130 or DBP >= 85. Low: SBP < 90 or DBP < 60. Otherwise Normal |
| Glucose | Normal < 100, Prediabetes 100-125, Diabetes Range >= 126 |
| Lipids | High: total cholesterol >= 240, LDL >= 160, triglycerides >= 200, or HDL < 40. Borderline: total cholesterol >= 200, LDL >= 130, triglycerides >= 150, or HDL < 50. Otherwise Healthy |
| Liver | High Liver Stress: AST > 100, ALT > 100, or GGT > 150. Mildly Elevated: AST > 40, ALT > 40, or GGT > 60. Otherwise Healthy |
| Kidney | Urine protein only: Kidney Risk for +1 or higher, Borderline for Trace, otherwise Normal (serum creatinine is not used) |
| Anemia | Men: < 13.5 anemia, > 17.5 elevated. Women: < 12.0 anemia, > 16.0 elevated |
| Vision | Severe / Unmeasurable (code 9.9), Low (< 0.5), Mildly Reduced (< 1.0), Normal (>= 1.0), using the weaker eye |
| Hearing | Normal, One Ear Abnormal, Both Ears Abnormal |

## Power BI Report

- **Data model:** five CSV tables linked by `RowID` (1:1), plus a measures table (`_Measure Table`) and a `Risk Indicators` table for KPI and summary visuals.
- **Pages:**
  1. **Population Health Overview:** gender and lifestyle distribution, key KPIs, blood pressure by age, glucose by BMI.
  2. **Cardiometabolic Risk Analysis:** blood pressure, glucose and lipid risk by lifestyle group, and a table showing how risks co-occur.
  3. **Obesity:** blood pressure and liver status by BMI category, and the effect of central obesity.
  4. **Liver & Kidney Health:** liver and kidney status by smoking and drinking status, and urine protein detail.
  5. **Other Health Effects:** vision, hearing and anemia.
- **Interactivity:** slicers for gender, age group, smoking and drinking status, and lifestyle group, plus navigation buttons.

## Key Findings

- **Silent and widespread cardiometabolic risk:** 36% high blood pressure, 37.5% abnormal glucose, 30% high-risk lipids. These risks tend to co-occur: abnormal glucose rises from 24% (healthy lipids, normal BP) to 54% (high-risk lipids, high BP).
- **Age and weight explain blood pressure more than habits:** high blood pressure rises from 15% to 67% across weight categories and from 21% to 54% across age groups. Comparing men with men, the blood pressure difference between the "smoking and drinking" group and the baseline group almost disappears (42.8% vs 40.6%).
- **Liver is where habits show most clearly:** abnormal liver markers are 14% in never-smokers vs 35% in current smokers, and 14.5% in non-drinkers vs 27.6% in drinkers. The effect is clearer in men and when smoking and drinking are combined.
- **No kidney differences:** about 94% have normal kidney status regardless of smoking or drinking (based on urine protein only).
- **Other effects follow age and sex:** vision problems rise from 41% (ages 20-34) to 90% (65+); anemia is 12.2% in women vs 6.0% in men.

## Limitations

- Cross-sectional data (one screening per person): shows association, not causation.
- Alcohol is recorded as yes / no, with no amount or frequency.
- Thresholds are screening indicators, not diagnoses.
- Groups differ in age and sex (the "smoking and drinking" group is mostly men), so raw group comparisons can mislead; same-sex comparisons are recommended.
- The `Low / Non-Active Risk` group includes former smokers.
- Kidney status uses urine protein only; serum creatinine (and eGFR) is not used.
- Vision is a screening measurement, so "reduced vision" does not necessarily mean disease.

## Possible Next Steps

- Add an eGFR-based kidney assessment from serum creatinine.
- Separate former smokers from the baseline group.
- Longitudinal follow-up of the same individuals and a predictive model.
