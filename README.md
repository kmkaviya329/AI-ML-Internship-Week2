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

## Week 2 – Exploratory Data Analysis (EDA)

### Objective
To explore the Titanic dataset and understand passenger survival patterns.

### Methodology
- Loaded and inspected the cleaned Titanic dataset.
- Analysed passenger survival, gender, age, passenger class and ticket fare.
- Created six visualisations using Matplotlib and Seaborn.
- Added insights to understand the patterns in the dataset.

### Key Findings
- More passengers did not survive than survived.
- The dataset contained more male passengers than female passengers.
- Passenger ages and ticket fares showed different distributions.
- Survival patterns varied across passenger classes.

### Tools Used
Python, Pandas, Matplotlib and Seaborn.

### Learning Outcome
Learned how to explore datasets, create visualisations and interpret data to identify meaningful patterns.

# Week 2 – Feature Engineering

## Objective
To create new meaningful features from the Titanic dataset and measure their impact on Machine Learning model performance.

## Dataset
Titanic Dataset – Cleaned Train Data (`cleaned_train.csv`).

## Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Work Performed
Created five new features:

1. **FamilySize:** Calculates the total number of family members travelling with a passenger.
2. **IsAlone:** Identifies whether a passenger travelled alone.
3. **TitleCode:** Converts passenger titles into numerical values.
4. **AgeGroup:** Categorises passengers based on age.
5. **FarePerPerson:** Calculates the fare per family member.

## Model Evaluation
- Used Random Forest Classifier.
- Trained a baseline model using original features.
- Trained another model using original and engineered features.
- Compared model accuracy before and after feature engineering.
- Visualised feature importance to understand the contribution of each feature.

## Learning Outcomes
- Learned how to create meaningful features from existing data.
- Understood the importance of feature engineering in Machine Learning.
- Learned how to compare model performance using accuracy.
- Understood feature importance in a Random Forest model.

## Notebook
`feature_engineering.ipynb`