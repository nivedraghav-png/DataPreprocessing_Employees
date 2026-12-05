# ML Assignment 1 – Data Preprocessing

## Project Overview

The main objective of this project is to design and implement a data preprocessing system that handles common data-related problems such as missing values, duplicate records, inconsistent formatting, outliers, and noise.

Data preprocessing improves the quality, reliability, and usefulness of data before applying machine learning algorithms.

## Dataset

**Dataset Name:** Employee.csv

The dataset contains employee information, including:
- Company
- Age
- Salary
- Place
- Country
- Gender

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 1. Data Exploration

- Loaded and inspected the employee dataset.
- Checked the number of rows and columns.
- Identified unique values in each feature.
- Calculated the number of unique values.
- Performed statistical analysis using `describe()`.
- Renamed columns for better readability.

## 2. Data Cleaning

- Identified missing values in the dataset.
- Replaced age values of 0 with NaN.
- Removed duplicate records.
- Identified and corrected inconsistent categorical values.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using mode imputation.
- Detected potential outliers using the IQR method.
- Visualised outliers using boxplots.

## 3. Data Analysis

- Filtered employees whose age is greater than 40 and salary is less than 5000.
- Created a scatter plot to visualise the relationship between age and salary.
- Counted the number of employees from each place.
- Represented place-wise employee counts using a bar chart.

## 4. Data Encoding

Converted categorical variables into numerical representations using One-Hot Encoding.

- Applied One-Hot Encoding to company and place.
- Retained gender as it was already represented numerically.
- Removed the country column during encoding because it contained only one unique value.

## 5. Feature Scaling

Applied two feature scaling techniques using Scikit-learn:

**StandardScaler**
- Standardises numerical features.
- Transforms values to have approximately zero mean and unit variance.

**MinMaxScaler**
- Scales numerical features into a range between 0 and 1.

Applied both techniques to the age and salary columns.

## Conclusion

In this project, employee data was explored, cleaned, analysed, encoded, and scaled.

Missing values, duplicate records, inconsistent categorical values, and potential outliers were handled using appropriate preprocessing techniques.

Data visualisation was performed to understand employee age, salary, and location distribution.

Finally, categorical encoding and feature scaling were applied to prepare the dataset for machine learning applications.

## Author

**Nived Kunhi Puthiyaveettil**
