# Week 2 Internship Task – Data Cleaning

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset obtained from Kaggle using Python.

## Tools and Libraries Used
- Python 3.11
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
- Dataset: Titanic Training Dataset
- Original rows: 891
- Original columns: 12

## Data Cleaning Steps

### 1. Handling Missing Values
- Filled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Removed the Cabin column because it contained many missing values.

### 2. Outlier Detection and Handling
- Used the Interquartile Range (IQR) method.
- Detected outliers in Age and Fare.
- Applied IQR capping to handle extreme values.

### 3. Categorical Data Encoding
- Applied One-Hot Encoding to Sex and Embarked.
- Converted categorical values into numerical columns.

### 4. Saving the Cleaned Dataset
- Saved the cleaned dataset as `cleaned_train.csv`.
- Stored it inside the dataset folder.

## Final Results
- Final rows: 891
- Final columns: 12
- Total missing values: 0
- Outlier handling: Completed
- Categorical encoding: Completed

## Project Structure
```text
AI_ML_Internship_Week2/
├── dataset/
│   ├── train.csv
│   └── cleaned_train.csv
├── data_cleaning.ipynb
└── README.md
```

## Conclusion
Successfully completed data cleaning and preprocessing of the Titanic dataset using Python. The cleaned dataset is ready for further data analysis and machine learning tasks.