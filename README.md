# FIT3152 Data Analytics - Assignment 2: Social Organization Confidence Classification

## 📌 Project Overview
This repository contains the complete R implementation and analysis report for **FIT3152 (Data Analytics) Assignment 2 (Semester 1, 2026)** at Monash University. 

The objective of this project is to explore, implement, and evaluate various **Machine Learning Classification Models** using a modified dataset from the **World Values Survey (WVS)**. The task involves predicting the level of public confidence (re-coded into binary classes: `1` for High Confidence, `0` for Low Confidence) in three distinct social organizations, based on 30 specific participant attributes across 20,000 observations.

---

## 🛠️ Tech Stack & R Packages
* **Language:** R 
* **Environment:** RStudio / R Markdown
* **Core Algorithms:** * Decision Tree (`rpart`)
    * Naïve Bayes (`e1071`)
    * Bagging & Boosting (`adabag` / `ipred`)
    * Random Forest (`randomForest`)
    * Artificial Neural Networks (ANN) (`nnet` / `neuralnet`)
* **Evaluation Metrics:** Confusion Matrix, Accuracy, Precision, Recall, F1-Score, ROC Curves, and AUC.

---

## 📂 Repository Structure
* `WVSBinaryExtract.csv` - The primary dataset extracted from WVS Wave 7 (Subject to university data-sharing policies).
* `assignment2_analysis.R` - Cleaned, commented R script for data pre-processing, modeling, and evaluation.
* `report.pdf` - The final comprehensive analytical report (approx. 8-10 pages) covering data exploration, model comparisons, investigative findings, and hyperparameter tuning.
* `README.md` - Project documentation.

---

## 📊 Key Tasks Implemented

### Part 1: Data Exploration & Pre-processing (Q1 - Q3)
* Analyzed the class imbalance by checking the proportions of "High" vs. "Low" confidence for the three assigned target variables.
* Described and cleaned predictor attributes, handling missing data or anomalies, and omitting invalid columns.
* Partitioned the 20,000 observations into a **70% Training Set** and a **30% Test Set** using a student ID as a pseudo-random seed.

### Part 2: Model Implementation & Evaluation (Q4 - Q7)
* Trained 5 distinct classifiers for each of the three binary class variables using default parameters.
* Constructed **Confusion Matrices** and compared metrics (Accuracy, Precision, Recall, F1).
* Plotted multi-curve **ROC Curves** (5 curves per plot) and computed the **AUC** to determine the "best" and "worst" performing models.

### Part 3: Investigative & Advanced Tasks (Q8 - Q12)
* **Attribute Importance:** Evaluated ensemble models to discover dominant predictors and features that can be safely pruned.
* **Model Optimization:** Improved the worst-performing ensemble model via hyperparameter optimization, feature selection, and cross-validation, demonstrating improvement via F1-score and AUC increments.
* **Temporal & Geospatial Deep Learning:** Built an **Artificial Neural Network (ANN)** to predict confidence trends over time (across different survey Waves) for the country with the largest sample size.

---

## 🚀 How to Run the Code

1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/FIT3152-Data-Analytics-Assignment2.git](https://github.com/YOUR_USERNAME/FIT3152-Data-Analytics-Assignment2.git)

   install.packages(c("rpart", "e1071", "adabag", "randomForest", "ROCR", "nnet"))
