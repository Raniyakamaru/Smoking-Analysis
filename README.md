# SMOKING AND HEALTH ANALYSIS DASHBOARD
Student name: Raniya Kamaru | Tools used: Power BI

## 1.Project Overview
The Smoking and Health Analysis Dashboard is an interactive Power BI project designed to explore the relationship between smoking patterns, patient demographics, blood pressure risk categories, cholesterol levels, diagnosed organs, and recorded health conditions. The dashboard brings key patient indicators together in one place to support exploratory analysis and make patterns in the dataset easier to understand.

## 2. Dataset
- Dataset name:smoking_health_analysis
- total records:10000
- total columns: 15
- total rows:10001
- data format: Power BI(.pbix)
  
## 3. Data preparation 
The report model and visual fields indicate that the analysis uses patient identifiers, demographic groups, smoking information, cardiovascular indicators, and health-condition fields. The dashboard presents the data through grouped categories and aggregated measures, including patient counts, average cigarettes per day, and average total cholesterol. A reproducible preparation process should document the following steps. 

1. Inspect the source data: confirm the source, row count, column definitions, and data types.
2. Check patient identifiers: identified missing or duplicate Patient_ID  values before using them for patient counts.
3. Validate categories: standardise age groups, smoking-status labels, blood-pressure categories, diagnosed organs, and health-condition labels.
4. Check numeric fields: validate Cigerettes_per_day and Total_cholestrol_mg_dL, including missing, invalid, or implausible values.
5. Review missing values: identify missing smoking status, age group, exposure category, and health-condition information. Avoid treating missing values as zero unless justified.
6. Create or verify aggregations: confirm whether patient counts use distinct patients or rows, and document the averaging and grouping logic.
7. Validate the dashboard: compare KPI totals and chart totals against the cleaned data.

## 4. KPI Definitions
KPI: Formula: Value: Definition

- Total Patients: COUNT(Patient_ID): 10000: Total number of patient records
- Current smokers: CALCULATE(COUNT(Patient_ID), Smoker_status = "Current Smoker"): 3.02k: Number of patients currently smoking
- patients with organ category: COUNT(Patient_ID)where Diagnosed_organ is not blank:7.2k: Patients with a recorded diagnosed organ category
- patients with health conditions: COUNT(Patient_ID) where Health_Condition is not blank:5.8k : patients with a recorded health condition 

## 5. Dashboard Preview
<img width="971" height="555" alt="SMOKING AND HEALTH ANALYSIS DASHBOARD" src="https://github.com/user-attachments/assets/5e9f93c6-67a6-49e8-841a-d6644e3cd98f" />

## 6.Key Findings
Based on the visible dashboard:
- Former smokers are the largest smoking-status group.They account for approximately 42.6% of the patient population, compared with 30.15% current smokers and 27.22% never smokers.
- The 60+ age group has the largest patient count in the age distribution chart. The 18–29 group has the smallest count.
- The High blood pressure risk category is the largest group in the BP risk distribution, followed by Lower Range and Elevated.
- Current smokers report the highest average daily cigarette consumption in the cigarettes-per-day chart. The displayed value is approximately 17 cigarettes per day.
- Average cholesterol levels appear similar across the three BP risk categories in the chart. The displayed averages are around the mid-190s mg/dL; exact values should be checked in the report or underlying data.
- The current-smoker age chart shows the largest count in the 60+ group, with lower counts across the younger age groups.
- The health-condition and estimated-exposure chart shows recorded conditions across both exposure groups. The dashboard alone does not establish that smoking exposure caused those conditions.
These are descriptive observations from the displayed charts, not evidence of causation or individual medical risk.

## 7. Recommendations 
- Prioritise smoking-cessation awareness: Use the current-smoker segment to understand where cessation education and support may be most relevant.
- Investigate age-group patterns: Examine smoking status and health indicators by age group to identify differences that may warrant further study.
- Review blood pressure risk: Explore how smoking status, age, and cholesterol levels vary across blood pressure categories.
- Validate exposure comparisons:Confirm how estimated smoking exposure is defined and calculated before drawing conclusions from health-condition comparisons.
- Improve data quality documentation:Record the source, collection period, definitions, missing-value treatment, and calculation logic.
- Extend the analysis: If suitable data is available, add filters and comparisons by sex, smoking duration, pack-years, and other relevant patient characteristics.

## 8. How to use a dashboard 
- Open SMOKING ANALYSIS RANIYA.pbix using Microsoft Power BI Desktop.
- Select a chart or data category to cross-filter other visuals, where interactions are enabled.
- Hover over chart elements to view available tooltips and values.
- Use the report pages to explore the different analysis objectives. The project contains pages named Objective 1, Objective 2, Objective 2.1, Objective 3, Objective 4, Objective 4.1, and DASHBOARD.
- Use the dashboard page for a consolidated view of the headline KPIs and key comparisons.

## 9. Limitations 
- KPI values and chart labels are displayed in rounded form, so exact counts and averages should be verified in Power BI.
- The dashboard does not provide enough information to confirm the definitions behind every KPI, including whether patient counts are distinct counts or record counts.
- The meaning and calculation method of Estimated Smoking Exposure  are not documented in the visible dashboard.
- The report does not establish a causal relationship between smoking and any recorded health condition.
- The displayed associations may be affected by age, other health factors, missing values, sample composition, and other confounding variables.
- The dashboard is descriptive. It does not provide a clinical assessment, diagnosis, or personalised health advice.
- The dashboard screenshot does not expose all underlying data, transformations, DAX measures, or filter settings. These should be documented separately for full reproducibility.
