This looks like a fantastic portfolio piece for a Data Analyst or BI Developer role! You've combined complex DAX, time intelligence, and advanced visuals like the decomposition tree and scatter plot play axis.

Here is a clean, professional, and human-sounding README file you can copy and paste directly into your GitHub repository.

---

# Lung Cancer Analytics & Trends Dashboard

## Overview

This Power BI project provides a comprehensive analysis of lung cancer patient data, tracking diagnostic trends, survival rates, and patient demographics from 2015 to 2025. The dashboard is designed to give medical professionals and researchers a clear view of how cancer stages, lifestyle choices (like smoking), and treatment years impact overall patient outcomes.

## Data Cleaning & Transformation (Power Query)

Before building the visuals, the raw dataset required significant cleaning to ensure accurate time-intelligence calculations:

* **Data Type Corrections:** Fixed issues with the `Year` column where Whole Numbers were being incorrectly parsed as historical dates (e.g., 1905). Converted these to Text, added proper prefixes, and transformed them into valid Date data types.
* **Standardization:** Ensured consistent naming conventions for clinical categorical data like `Cancer_Stage` and `Smoking_Status`.

## Data Modeling

To enable accurate Year-over-Year (YoY) analysis, a custom, continuous Date Table was generated using DAX.

* A one-to-many active relationship was established between the `DateTable[Date]` and the main `lung_cancer_dataset[Diagnosis_Date]`.

## Key DAX Measures

Several custom DAX measures were created to drive the KPIs and time-intelligence visuals:

**Core Metrics:**

```dax
Total Patients = DISTINCTCOUNT('lung_cancer_dataset'[Patient_ID])
Total Survived = CALCULATE([Total Patients], 'lung_cancer_dataset'[Survived] = "Yes")
Total Deaths = CALCULATE([Total Patients], 'lung_cancer_dataset'[Survived] = "No")
Survival Rate % = DIVIDE([Total Survived], [Total Patients], 0)

```

**Time Intelligence (YoY Growth):**

```dax
Patients Last Year = CALCULATE([Total Patients], SAMEPERIODLASTYEAR('DateTable'[Date]))
YoY Patient Growth = [Total Patients] - [Patients Last Year]
YoY Growth % = DIVIDE([YoY Patient Growth], [Patients Last Year], 0)

```

## Dashboard Breakdown

Page 1: "LUNG CANCER DASHBOARD" Overview 

The landing page focuses on high-level KPIs and historical growth trends.

* 
**Dynamic Slicers:** Users can filter the entire page by Year , Age , Alcohol consumption , and Cancer_Stage.


* 
**Primary KPIs:** Quickly displays that out of 1500 Total Patients , there are 553 Total Survived and 947 Total deaths. It also tracks the Metastasis Rate % at 28% and overall Survival % at 37%.


* 
**Trend Analysis:** Features a Line Chart tracking "Total Patients by Year" and a Waterfall chart visualizing the "YoY patients Growth by Year" to clearly highlight unit increases and decreases.


* 
**Stage Comparison:** A clustered bar chart compares "Patients Last Year and Total Patients by Cancer_Stage" , showing the breakdown across Stage I, Stage II, Stage III, and Stage IV.



### Page 2: Patient Demographics & Clinical Details

The second page dives deeper into the specific patient profiles and geographical data.

* 
**Stage Ranking:** A Ribbon Chart tracks "Total Cancer Patients By Cancer stage", showing how the prevalence of different stages has shifted over the years.


* 
**Geographical Mapping:** A filled map visualizes "YoY patients Growth by Country"  across a global layout.


* 
**Animated Clinical Insights:** A scatter plot with a play axis animates the relationship between "Avg Tumor Size cm and Avg Survival Months by Cancer_Stage and Year" , allowing users to watch the clinical outcomes shift from 2015 to 2025.


* 
**Demographic Breakdown:** Donut charts cleanly display the "Smoker % by Smoking_Status" (splitting patients into Former Smoker, Current Smoker, and Never Smoked ) and the "Survival % by Gender".



## Tools Used

* **Power BI Desktop:** Data modeling, DAX formulation, and visualization layout.
* **Power Query:** ETL processes and data type formatting.

---

Would you like me to walk you through the steps of uploading your Power BI file (or a PDF version of it) to your GitHub repository so recruiters can easily see it?
