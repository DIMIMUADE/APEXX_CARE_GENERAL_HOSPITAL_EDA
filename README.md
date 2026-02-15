# Patient Data Analysis – Apex Care General Hospital (Python)

## Project Overview
This project involves exploratory data analysis (EDA) on patient records from Apex Care General Hospital. The goal was to understand the dataset, clean it,
perform statistical analysis, and extract insights, including calculating Length of Stay (LOS) and analyzing patient demographics, admissions, and billing information.
The analysis provides a clear view of hospital operations and patient trends, supporting data-driven decisions for improving efficiency and patient care.

## Dataset
The dataset includes patient records with the following columns:

- Age
- Gender
- Blood Type
- Medical Condition
- Date of Admission
- Admission Year
- Admission Type (e.g., Emergency, Scheduled)
- Room Number
- Discharge Date
- Length of Stay (derived)
- Test Results
- Insurance Provider
- Billing Amount

## Data Cleaning & Preparation
Using Python (pandas and numpy), the following steps were performed:

1. Checked for missing or null values and handled them appropriately  
2. Converted date columns to datetime format  
3. Calculated Length of Stay by subtracting the admission date from the discharge date  
4. Corrected inconsistencies in numerical and categorical data  
5. Performed basic statistical checks to ensure data quality  


## Analysis & Visualization
1. Explored the dataset to understand distributions and patterns for:  
   - Age, Gender, Blood Type, Medical Condition  
   - Admission Type, Room Number, Insurance Provider  
   - Billing Amount and Length of Stay  

2. Calculated descriptive statistics: mean, median, min, max, and counts for numerical columns  

3. Created feature columns like Length of Stay for further analysis  

4. Visualized insights using seaborn and matplotlib:  
   - Bar charts for patient distribution by age, gender, and medical condition  
   - Histograms for Length of Stay and Billing Amount  
   - Boxplots and countplots to analyze categorical and numerical relationships  


## Tools & Technologies Used
- Python: pandas, numpy, seaborn, matplotlib
  

## Outcome / Insights
The EDA provided insights including:

- Distribution of patients by demographics and medical conditions  
- Average Length of Stay per patient  
- Patterns in billing amount across patient groups  
- Observations that can help improve hospital workflow and patient management  

## Recommendations
- Review departments with longer Length of Stay to improve patient flow  
- Optimize scheduling for emergency and high-admission periods  
- Monitor billing patterns across insurance providers for consistency  
- Ensure accurate and complete patient data entry for better analysis  

