# part4_visualization_ml.ipynb
# Student Performance Analysis & Prediction

 

## Assignment Overview

This project is part of **Assignment – Part 4: Data Visualization & Machine Learning**. 

The goal of the assignment is to analyse student performance data, create meaningful visualizations, and build a basic machine learning model to predict whether a student will pass or fail.

 

The project demonstrates an end‑to‑end workflow including:

- Data exploration using Pandas

- Data visualization using Matplotlib and Seaborn

- Building and evaluating a classification model using scikit‑learn

 

The implementation is provided as a **Jupyter / Google Colab notebook**.

 

---

 

## Dataset

The dataset is stored in **`students.csv`** and contains performance details for 15 students.

 

### Columns:

- `name` – Student name

- `math`, `science`, `english`, `history`, `pe` – Subject scores

- `attendance_pct` – Attendance percentage

- `study_hours_per_day` – Average study time per day

- `passed` – Target variable (1 = Pass, 0 = Fail)

 

The dataset is intentionally small to allow manual inspection of each row and to focus on understanding the workflow rather than achieving high model accuracy.

 

---

 

## Tasks Implemented

 

### ✅ Task 1: Data Exploration (Pandas)

- Loaded and inspected the dataset using `.head()`

- Displayed dataset shape and data types

- Generated summary statistics for numeric fields

- Counted pass/fail outcomes

- Calculated average subject scores for passing vs failing students

- Identified the student with the highest overall subject average

 

---

 

### ✅ Task 2: Data Visualization (Matplotlib)

The following plots were created, saved as `.png` files, and rendered in the notebook:

 

1. **Bar Chart** – Average score per subject 

2. **Histogram** – Distribution of math scores (with mean line) 

3. **Scatter Plot** – Study hours vs average score (Pass vs Fail) 

4. **Box Plot** – Attendance comparison (Pass vs Fail) 

5. **Line Plot** – Math and Science scores for each student 

 

All plots include appropriate titles, axis labels, and legends where required.

 

---

 

### ✅ Task 3: Data Visualization (Seaborn)

Two Seaborn visualizations were created and saved:

 

6. **Bar Plot** – Average Math and Science scores split by Pass/Fail 

7. **Scatter Plot with Regression** – Attendance vs average score, separated by outcome 

 

A short code comment compares the experience of using Seaborn versus Matplotlib.

 

---

 

### ✅ Task 4: Machine Learning (scikit‑learn)

A **Logistic Regression** classifier was built to predict student outcomes.

 

Steps included:

- Feature and target separation

- Train/test split (80% / 20%)

- Feature scaling using `StandardScaler`

- Model training and evaluation

- Detailed test‑set evaluation showing prediction correctness per student

- Feature importance analysis using model coefficients

- Visualization of feature contributions

- Bonus prediction for a new, unseen student

 

Due to the small dataset size, variable accuracy scores are expected and acceptable.

 

---

 

## Files in This Repository
