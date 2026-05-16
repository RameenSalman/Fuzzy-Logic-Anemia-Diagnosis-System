
# Fuzzy Anemia Diagnosis System

## Overview

This project is a fuzzy inference system built in Python using **scikit-fuzzy** to classify anemia into three categories:

* Microcytic Anemia (Iron Deficiency / Thalassemia)
* Normocytic Anemia (Chronic Disease)
* Macrocytic Anemia (B12/Folate Deficiency)

It uses hematological parameters (Hb, MCV, MCH, RDW) and fuzzy logic rules to mimic clinical reasoning and produce confidence-based predictions.

---

## Features

* Fuzzy logic-based medical classification system
* Membership functions for hematology parameters
* Rule-based inference engine
* Confidence score output for each anemia type
* Patient-wise prediction and evaluation
* Accuracy calculation excluding borderline cases
* Visualization of membership functions and results

---

## Dataset

Input dataset must include:

* Patient ID
* Hb (g/dL)
* MCV (fL)
* MCH (pg)
* RDW (%)
* True Diagnosis

Missing Hb values are handled using median imputation based on chronic disease group.

---

## Tech Stack

* Python
* NumPy
* Pandas
* scikit-fuzzy
* Matplotlib

---

## How It Works

1. Load and preprocess dataset
2. Define fuzzy membership functions
3. Apply rule-based inference system
4. Compute confidence scores for each diagnosis group
5. Predict final diagnosis based on highest confidence
6. Evaluate model accuracy

---

## Output

* Predicted diagnosis per patient
* Confidence scores for each anemia type
* Accuracy report (excluding borderline cases)
* Visualization of fuzzy membership functions

---

## Results

* Generates group-wise accuracy metrics
* Saves final predictions to `diagnosis_results.csv`

---

## File Structure

* `main.py` → Core fuzzy logic system
* `dataset.xlsx` → Input dataset
* `diagnosis_results.csv` → Output results

---

## Note

This is a rule-based fuzzy system for educational and research purposes, not a clinical diagnostic tool.
