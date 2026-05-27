# Medical Cost Drivers & Risk Profiling Analysis

## Project Overview
This project delivers an advanced Exploratory Data Analysis (EDA) on healthcare demographics and insurance costs, focusing heavily on feature correlation, risk-driver classification, and statistical data binning. 

The analysis investigates non-linear relationships between health attributes such as clinical Body Mass Index (BMI) categories and smoking status to determine what triggers the most significant spikes in annual medical billing.

## Core Dataset
The analysis utilizes the `insurance.csv` dataset (1,338 historical patient records) featuring:
* **Demographics:** `age`, `sex`, `children`, `region`
* **Health Profiles:** `bmi` (Body Mass Index), `smoker` (smoking status)
* **Target Variable:** `charges` (annual individual medical costs)

## Key Findings & Strategic Insights
* **The Smoker Risk Multiplier:** Smoking status is identified as the single most aggressive driver of extreme medical costs in the dataset. Being a smoker triggers an immediate, massive upward shift in baseline annual charges, overriding minor demographic variations.
* **The Obese Category Threshold:** Binning continuous BMI data into standard clinical tiers (*Underweight, Normal, Overweight, Obese*) reveals a powerful threshold effect. Healthcare charges scale moderately across the first three brackets but surge exponentially the moment a profile crosses into the **Obese** classification (BMI ≥ 30).
* **Regional Obesity Hotspots:** Aggregating metrics across US geographic zones indicates that the **Southeast region** possesses the highest average obesity percentage. This directly correlates with the elevated upper-quartile medical charges observed in regional distribution models.

## Repository Structure
```text
├── README.md               # Executive summary and analytical findings
├── M8 Case Study Code.ipynb # Interactive Jupyter Notebook with data binning and visualizations
└── insurance.csv           # Tabular insurance dataset
