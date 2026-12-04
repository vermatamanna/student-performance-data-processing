# Student Performance Data Preprocessing

## Project Overview

This project demonstrates data preprocessing techniques using Python on the UCI Student Performance dataset.

The main objective is to handle missing data, identify outliers, and study how preprocessing techniques affect the statistical characteristics of a dataset.

## Dataset

- **Source:** UCI Machine Learning Repository
- **Dataset:** Student Performance
- **Records:** 395 Mathematics student records
- **Features:** 33 attributes

Dataset link: https://archive.ics.uci.edu/dataset/320/student+performance

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Tasks Performed

### 1. Dataset Exploration
- Imported the dataset from UCI.
- Examined dataset structure and statistical summaries.

### 2. Missing Value Handling
- Mean Imputation
- Linear Interpolation

### 3. Outlier Detection
- Z-score Analysis
- Modified Z-score Analysis

### 4. Outlier Treatment
- Median replacement

### 5. Data Visualization
- Missing values heatmap
- Boxplots
- Histograms
- Before-and-after comparisons

### 6. Statistical Comparison
Compared mean, median, and standard deviation before and after preprocessing.

## Project Files

- `student_performance_preprocessing.ipynb` – Complete Python implementation.
- `cleaned_student_performance.csv` – Preprocessed dataset.
- `README.md` – Project documentation.

## How to Run

1. Open the notebook using Google Colab.
2. Run the cells sequentially.
3. The dataset is fetched directly from the UCI repository.
4. View the generated visualizations and statistical comparisons.
5. Download the cleaned CSV output.

## Conclusion

The project demonstrates how missing value treatment and outlier detection improve dataset completeness and consistency, supporting more reliable subsequent statistical analysis.

## Dataset Citation

Cortez, P. (2008). Student Performance. UCI Machine Learning Repository.

https://doi.org/10.24432/C5TG7T
