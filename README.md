# Smoking and Health Analysis Dashboard

**Student:** SHALINI GHOSH | **Tool used:** Power BI

## 1. Project overview
This interactive Power BI dashboard analyzes patient-level smoking and clinical health records to track smoking prevalence, recorded organ impact, and diagnosed health conditions. It is built for healthcare management and analysts who need to filter risk patterns by gender, region, and age group.

## 2. Dataset
The unedited source CSV in `data/` contains 10,000 patient rows across 15 columns: `Patient_ID`, `Age`, `Gender`, `Region`, `Diagnosis_Date`, `Smoking_Status`, `Cigarettes_Per_Day`, `Years_Smoking`, `Diagnosed_Organ`, `Health_Condition`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, and `Resting_Heart_Rate_bpm`. It covers three dashboard views: `OVERVIEW` (KPI summary), `THE SMOKE FILES` (smoking intensity, status split, organ impact, and cholesterol by BP risk), and `DEMOGRAPHICS & EXPOSURE` (demographic slicers, age-group ribbon chart, exposure treemap, and decomposition tree).

## 3. Data preparation
- Checks done: Verified numeric types on age, daily cigarettes, years smoking, cholesterol, systolic/diastolic BP, BMI, and heart rate, kept `Diagnosis_Date` untouched as received, and checked category labels (`"Current Smoker"`, `"No Recorded Organ Condition"`, and `"No Diagnosed Condition"`).
- Fields I created: `Age Group` (`18-29`, `30-44`, `45-59`, `60+`, `Under 18`), `BP Risk Category` (`High` for systolic >= 130 or diastolic >= 80, `Elevated` for systolic 120-129 with diastolic < 80, and `Lower Range`), and `Estimated Smoking Exposure` using pack-years `(Cigarettes_Per_Day / 20) * Years_Smoking` (`No Exposure (0)`, `Low (1-10 Pack-Years)`, `Moderate (11-20 Pack-Years)`, `High (20+ Pack-Years)`).
- How I treated non-condition records: Excluded `"No Recorded Organ Condition"` and `"No Diagnosed Condition"` inside the organ and condition KPI measures so healthy records do not inflate disease counts, while keeping all 10,000 rows intact in the dataset.

## 4. KPI definitions
- Total Patients = `DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID])`
- Current Smokers = `CALCULATE(DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]), 'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker")`
- Patients with Organ Category = `CALCULATE(DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]), 'Smoking_Health_Analysis'[Diagnosed_Organ] <> "No Recorded Organ Condition", NOT(ISBLANK('Smoking_Health_Analysis'[Diagnosed_Organ])))`
- Patients with Health Condition = `CALCULATE(DISTINCTCOUNT('Smoking_Health_Analysis'[Patient_ID]), 'Smoking_Health_Analysis'[Health_Condition] <> "No Diagnosed Condition", NOT(ISBLANK('Smoking_Health_Analysis'[Health_Condition])))`

## 5. Dashboard preview
![Dashboard Page 1](Screenshot%201%20(smoking%20analysis).png)
![Dashboard Page 2](Screenshot%202%20(smoking%20analysis).png)
![Dashboard Page 3](Screenshot%203%20(smoking%20analysis).png)
## 6. Key findings
1. Out of 10,000 total patients (10K on card display), roughly 3,000 (3K) are active `Current Smoker` records, making active smoking a major share of the tracked patient base.
2. Roughly 7,000 patients (7K) carry a recorded organ category and roughly 6,000 patients (6K) carry a diagnosed health condition, showing substantial clinical morbidity across the cohort.
3. Splitting patients by `BP Risk Category` and `Estimated Smoking Exposure` separates `High` blood-pressure and `High (20+ Pack-Years)` groups so reviewers can compare average cholesterol (`Total_Cholesterol_mg_dL`) and condition mix directly against `No Exposure (0)` baselines.

## 7. Recommendations
1. Prioritize preventive screening and cessation counseling for `Current Smoker` patients in the highest-count `Age Group` and `Region` segments highlighted by the Decomposition Tree and Ribbon chart.
2. Bundle routine lipid (`Total_Cholesterol_mg_dL`) and blood-pressure monitoring for patients in the `High` BP risk and `High (20+ Pack-Years)` exposure tiers, where recorded organ and health conditions cluster.
3. Track patients who already have a recorded organ category without a finalized diagnosis (the gap between ~7K organ records and ~6K diagnosed conditions) for follow-up clinical review.

## 8. How to use the dashboard
Use the bottom page tabs (`OVERVIEW`, `THE SMOKE FILES`, and `DEMOGRAPHICS & EXPOSURE`) to move between headline KPIs, clinical comparisons, and demographic breakdowns. On `DEMOGRAPHICS & EXPOSURE`, filter with the `Gender` and `Region` slicers, hover over bars and treemap tiles to inspect tooltips (`Total Patients`, `Average of BMI`, and `Average of Cigarettes_Per_Day`), and click the `+` nodes in the Decomposition Tree to drill down by `Region`, `Age Group`, `BP Risk Category`, and `Diagnosed_Organ`.

## 9. Limitations
The dataset captures a single patient-level snapshot without longitudinal follow-up visits after quitting, so it shows associations across smoking exposure, blood pressure, cholesterol, and organ conditions rather than proving individual medical causation.
