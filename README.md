Hospital Readmission and Healthcare Resource Utilization

Author: Nawaf Shuayl
Course: ISE291 – Introduction to Data Science
University: King Fahd University of Petroleum and Minerals (KFUPM)

Project Overview

This project analyzes hospital readmission among diabetic patients and investigates healthcare resource utilization using data science and machine learning techniques.

Project Objectives

* Identify patient groups with higher readmission risk.
* Analyze hospital resource utilization.
* Predict hospital readmission within 30 days.
* Support healthcare resource planning.

Dataset

The project uses the Diabetes 130-US Hospitals dataset from the UCI Machine Learning Repository, containing 101,766 hospital stays and 50 original variables collected between 1999 and 2008.

Methodology

* Data cleaning and preprocessing.
* Handling missing values and reviewing potential outliers.
* Exploratory data analysis and visualization.
* Categorical variable encoding.
* Patient-level training, validation, and testing split (60/20/20).
* Comparison of Decision Tree, Random Forest, and AdaBoost models.

Key Findings

* Patients with three or more previous inpatient stays had a 26.47% early readmission rate, compared with 8.61% for patients with no previous inpatient stays.
* Patients aged 70–79 accounted for 119,675 total bed-days.
* Patients aged 80–89 had the longest average hospital stay of 4.81 days.
* Random Forest achieved the highest validation balanced accuracy.

Model Performance

Metric	Test Result
Accuracy	64.92%
Balanced Accuracy	61.57%
Recall	57.25%
Precision	17.72%

My Contribution

My main contribution to the team project involved data discovery, data quality assessment, and data preparation.

Conclusion

The project demonstrates how data science can support hospital resource planning and identify patients who may require additional follow-up. However, the predictive model requires further improvement before clinical application.

Acknowledgments

This repository is an individual portfolio based on a collaborative ISE291 course project.

Data Source

UCI Machine Learning Repository – Diabetes 130-US Hospitals for Years 1999–2008.
