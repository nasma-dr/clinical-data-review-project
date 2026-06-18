# clinical-data-review-project
Clinical Data Review and Query Management Project using Excel
# Clinical Data Review & Query Management Project

## Overview

This project simulates real-world clinical data management activities, focusing on data review, discrepancy identification, and query management using a multi-visit clinical trial dataset.

## Objective

To perform structured clinical data validation and generate queries for inconsistencies, similar to workflows used in clinical data management systems.

## Dataset Description

The dataset includes:

* Subject ID
* Demographics (DOB, Age, Gender)
* Visit information (Visit, Visit Date)
* Laboratory values (Hemoglobin)
* Vital parameters (Weight)
* Adverse Events (AE, AE Start Date)
* Concomitant Medication
* Pregnancy Status

## Key Validations Performed

* Age vs DOB mismatch
* Missing data (e.g., Hb values)
* Visit sequence issues (Visit 2 before Visit 1)
* Out-of-range values (Weight, Hemoglobin)
* Cross-field validation:

  * Gender vs Pregnancy Status
  * AE vs AE Start Date
* Temporal checks:

  * AE date before Visit date
  * AE date before study start

## Query Management

* Created a structured Query Log
* Generated multiple queries per subject where required
* Ensured each discrepancy is tracked independently
* Used professional and non-accusatory query language

## Tools Used

* Microsoft Excel

## Learning Outcomes

* Understanding of clinical data cleaning workflows
* Practical exposure to discrepancy management
* Ability to write professional clinical queries
* Simulation of validation logic used in EDC systems

## Author

[Your Name]
