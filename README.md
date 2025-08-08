# Student Performance Analysis — Internship Task 1

## Overview
Analysis of student-mat dataset to answer specific questions on grades, study time, and gender differences.

## Steps
1. Load dataset using pandas (semicolon separator).
2. Clean data (duplicates, missing values).
3. Perform calculations:
   - Average G3
   - Count of G3 > 15
   - Correlation between studytime and G3
   - Gender-wise average G3
4. Create visualizations:
   - Histogram of G3
   - Scatter: studytime vs G3
   - Bar: average G3 by gender

## Results
- Average G3: 10.41
- Students > 15: 40
- Correlation: 0.098 (weak positive)
- Males scored slightly higher than females

## How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook
