# Smoking-Health-Risk

## 1. Project Overview

This project explores a large health screening dataset (`smoking_drinking_200k.csv`, 200,000 rows and 24 columns) to study how smoking and alcohol consumption relate to key biometric and clinical health indicators, and whether those habits explain health risk better than other factors such as age, weight and sex.

To make the data easier to understand for non-technical audiences, the raw measurements were cleaned, transformed into clear health risk categories, and split into a relational schema for interactive reporting in Power BI.

**Main question:** Are smoking and alcohol the main drivers of health risk in this population, or do other factors explain more?

**Short answer:** Not by themselves. Age, weight and sex explain blood pressure and glucose risk more than smoking and alcohol do. The clearest habit-related signal appears in liver indicators, especially in men and in combination with alcohol. See [Key Findings](#7-key-findings).

## 2. Tools & Technologies

- **Python (pandas, numpy):** data cleaning, handling of anomalous codes, feature engineering (raw metrics to readable health categories), and exporting the tables (`grad.py`).
- **Microsoft Excel:** quick inspection of the raw and processed CSV files.
- **Power BI:** data model (1:1 relationships on `RowID`), DAX measures, and a 5-page interactive dashboard (`FINALLY (1).pbix`).

## 3. Repository Contents

| File | Description |
|---|---|
| `smoking_drinking_200k.csv` | Raw dataset (200,000 rows, 24 columns) |
| `grad.py` | Cleaning, transformation and export script |
| `demographics.csv`, `lifestyle.csv`, `cardiometabolic.csv`, `organ_health.csv`, `other_health.csv` | Cleaned categorical tables (199,999 rows each) |
| `FINALLY (1).pbix` | Power BI report |

**To reproduce:** place the raw CSV next to `grad.py`, run it to regenerate the five tables, then open the `.pbix` and refresh the data source paths.

## 4. Data Preparation & Feature Engineering Workflow

1. **Quality checks.** No missing values in the raw file, but several values were codes rather than real measurements:
   - **Duplicates:** 1 fully duplicated row removed (200,000 to 199,999 rows).
   - **Sight = 9.9** (not measurable): 635 values (left eye), 624 (right eye). The status was captured first (`Severe / Unmeasurable`), then the value was set to NaN.
   - **Waistline = 999:** 12 values set to NaN.
   - **gamma-GTP = 999:** 48 values set to NaN.
   - Text columns were trimmed (`strip()`), and the percentiles (P1, median, P99, P99.9, max) of the main numeric columns were reviewed. Other extreme values were kept because the categorical grouping limits their influence.
2. **Indexing (`RowID`).** A unique `RowID` from 1 to 199,999 was added as the primary key across all tables.
3. **Feature engineering.** Raw numeric measurements were converted into standardized health categories (see section 6) and the original raw columns were dropped from the exported tables. `waistline` was **used** to derive `Central_Obesity_Status`; it is not exported as a raw column.
4. **Schema normalization.** The processed data was split into five 1:1 tables linked by `RowID`. The split is by subject area for organization; it is not a technical requirement.

## 5. Dataset Structure (Data Dictionary)

All five tables have 199,999 rows and share a 1:1 relationship through `RowID`.

| Table | Columns | Description |
|---|---|---|
| `demographics.csv` | `RowID`, `Gender`, `Age_Group`, `BMI_Category`, `Central_Obesity_Status` | Sex, age band, weight category (BMI), and waist-based central obesity |
| `lifestyle.csv` | `RowID`, `Smoking_Status`, `Drinking_Status`, `Lifestyle_Risk_Group` | Smoking (never / former / current), drinking (yes / no), and a combined group |
| `cardiometabolic.csv` | `RowID`, `BP_Category`, `Glucose_Status`, `Lipid_Status` | Blood pressure, blood glucose and lipid risk categories |
| `organ_health.csv` | `RowID`, `Liver_Health_Status`, `Kidney_Health_Status`, `Urine_Protein_Status` | Liver enzyme status, and kidney status based on urine protein |
| `other_health.csv` | `RowID`, `Vision_Status`, `Left_Hearing`, `Right_Hearing`, `Hearing_Status`, `Anemia_Status` | Vision, hearing, and hemoglobin-based anemia status |

## 6. Category Definitions (Methodology)

The thresholds are screening-oriented, designed for early warning rather than diagnosis.

| Indicator | Categories and rules |
|---|---|
| Age group | Young Adults 20-34, Early Middle Age 35-49, Late Middle Age 50-64, Seniors 65+ |
| BMI | Underweight < 18.5, Normal 18.5-24.9, Overweight 25-29.9, Obesity Class I 30-34.9, Obesity Class II+ >= 35 |
| Central obesity | Waistline >= 90 cm (men) or >= 85 cm (women) |
| Lifestyle risk group | Both (current smoker and drinker), Smoking Only, Drinking Only, Low / Non-Active Risk (not a current smoker and not a drinker; this group **includes former smokers**) |
| Blood pressure | Critical: SBP > 180 or DBP > 120. High: SBP >= 130 or DBP >= 85. Low: SBP < 90 or DBP < 60. Otherwise Normal |
| Glucose | Normal < 100, Prediabetes 100-125, Diabetes Range >= 126 |
| Lipids | High Lipid Risk: total cholesterol >= 240, or LDL >= 160, or triglycerides >= 200, or HDL < 40. Borderline: total cholesterol >= 200, or LDL >= 130, or triglycerides >= 150, or HDL < 50. Otherwise Healthy |
| Liver | High Liver Stress: AST > 100, or ALT > 100, or GGT > 150. Mildly Elevated: AST > 40, or ALT > 40, or GGT > 60. Otherwise Healthy |
| Kidney | Based on urine protein only: Kidney Risk (Proteinuria) for +1 or higher, Borderline / Trace for Trace, otherwise Normal (serum creatinine is not used) |
| Anemia | Men: < 13.5 anemia, > 17.5 elevated. Women: < 12.0 anemia, > 16.0 elevated |
| Vision | Severe / Unmeasurable (code 9.9), Low Vision (< 0.5), Mildly Reduced (< 1.0), Normal Vision (>= 1.0), using the weaker eye |
| Hearing | Normal, One Ear Abnormal, Both Ears Abnormal |

## 7. Power BI Data Modeling & Visualization

- **Data model:** five CSV tables linked by `RowID` (1:1), plus a measures table (`_Measure Table`) and a `Risk Indicators` table used for KPI and summary visuals.
- **Dashboard pages (5):**
  1. **Population Health Overview:** who the people are (gender, lifestyle groups), key KPIs, blood pressure by age, glucose by BMI.
  2. **Cardiometabolic Risk Analysis:** blood pressure, glucose and lipid risk, by lifestyle group, with a table showing how risks co-occur.
  3. **Obesity:** blood pressure and liver status by BMI category, and the effect of central obesity.
  4. **Liver & Kidney Health:** liver and kidney status by smoking and drinking status, and urine protein detail.
  5. **Other Health Effects:** vision, hearing, and anemia.
- **Visuals:** KPI cards, bar / column and 100% stacked charts, donut and pie charts, a pivot table, and text boxes with key insights.
- **Interactivity:** slicers for gender, age group, smoking and drinking status, and lifestyle group, plus navigation buttons.

## 8. Key Findings

- **Silent and widespread cardiometabolic risk:** 36% high blood pressure, 37.5% abnormal glucose, and 30% high-risk lipids. These risks tend to co-occur: abnormal glucose rises from 24% (healthy lipids, normal BP) to 54% (high-risk lipids, high BP).
- **Age and weight explain blood pressure more than habits:** high blood pressure rises from 15% to 67% across weight categories and from 21% to 54% across age groups. When comparing men with men, the blood pressure difference between the "smoking and drinking" group and the baseline group almost disappears (42.8% vs 40.6%).
- **Liver is where habits show most clearly:** abnormal liver markers are 14% in never-smokers vs 35% in current smokers, and 14.5% in non-drinkers vs 27.6% in drinkers. The effect is clearer in men and when smoking and drinking are combined.
- **No kidney differences:** about 94% have normal kidney status regardless of smoking or drinking (based on urine protein only).
- **Other effects follow age and sex:** vision problems rise from 41% (ages 20-34) to 90% (65+); anemia is 12.2% in women vs 6.0% in men.

## 9. Limitations

- Cross-sectional data (a single screening per person): shows association, not causation.
- Alcohol is recorded as yes / no, with no amount or frequency.
- Thresholds are screening indicators, not diagnoses.
- Groups differ in age and sex (for example, the "smoking and drinking" group is mostly men), so raw group comparisons can mislead; same-sex comparisons are recommended.
- The `Low / Non-Active Risk` group includes former smokers.
- Kidney status uses urine protein only; serum creatinine (and eGFR) is not used.
- Vision is a screening measurement, so "reduced vision" does not necessarily mean disease.

## 10. Possible Next Steps

- Add an eGFR-based kidney assessment from serum creatinine.
- Separate former smokers from the baseline group.
- Longitudinal follow-up of the same individuals and a predictive model.
