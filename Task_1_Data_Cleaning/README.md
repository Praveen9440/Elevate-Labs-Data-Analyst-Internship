# Task 1: Data Cleaning and Preprocessing

## Objective
To clean and preprocess the marketing campaign dataset to ensure data quality, consistency, and readiness for analysis by identifying and resolving data quality issues, missing values, data type inconsistencies, and data entry errors.

## Dataset Used
The analysis was performed on the `marketing_campaign.csv` dataset, which contains customer marketing campaign data with 2,240 records and 29 columns covering customer demographics, purchase behavior, and campaign responses.

## Key Cleaning & Preprocessing Steps

### 1. **Delimiter Issue Resolution**
- **Issue Identified**: The CSV file was using tab delimiters instead of commas, causing pandas to read it as a single column instead of 29 separate columns.
- **Solution**: Reloaded the dataset using `pd.read_csv('marketing_campaign.csv', sep='\t')` to properly separate the 29 columns.
- **Impact**: Enabled proper data structure with 2,240 rows × 29 columns for subsequent analysis.

### 2. **Handling Missing Values**
- **Issue Identified**: 24 missing values in the 'Income' column (1.07% of the dataset).
- **Analysis**: Examined the income distribution and found it was right-skewed due to outliers, making the median more representative than the mean.
- **Solution**: Imputed missing values using median imputation ($51,381.50) instead of mean to avoid bias from outliers.
- **Rationale**: Median imputation is robust to outliers and maintains the original distribution characteristics better than mean imputation for skewed data.

### 3. **Correcting Data Types**
- **Issue Identified**: The 'Dt_Customer' column was stored as object (string) type instead of datetime.
- **Solution**: Converted the column to datetime format using `pd.to_datetime(df['Dt_Customer'], format='%d-%m-%Y')`.
- **Importance**: This conversion is crucial for time-based analysis, enabling date operations, sorting, filtering, and time-series analysis capabilities.

### 4. **Data Entry Error Correction**
- **Income Outliers**: Identified and corrected 1 record with an obvious data entry error (666,666 → 66,666).
- **Birth Year Errors**: Fixed 3 records with impossible birth years:
  - 1893 → 1993 (missing digit)
  - 1899 → 1999 (missing digit)  
  - 1900 → 2000 (missing digit)
- **Impact**: Eliminated impossible/improbable values while preserving legitimate high-value customers and elderly customers.

### 5. **Outlier Detection and Validation**
- **Method**: Used Interquartile Range (IQR) method to systematically identify outliers across key numerical columns.
- **Findings**: Identified outliers in Income, Year_Birth, MntWines, and MntFruits columns.
- **Action**: Corrected obvious data entry errors while preserving legitimate high-value customers and spending patterns that represent genuine business value.

### 6. **Data Quality Verification**
- **Comprehensive Check**: Performed final validation to ensure no missing values, duplicates, or data type issues remained.
- **Results**: Achieved 100% data completeness with 0 missing values and 0 duplicate records.
- **Data Integrity**: All remaining outliers were verified as legitimate business data points.

## Final Outcome

The data cleaning and preprocessing process resulted in a high-quality, analysis-ready dataset with the following characteristics:

- **Dataset Shape**: 2,240 rows × 29 columns
- **Data Completeness**: 100% (0 missing values)
- **Data Uniqueness**: 100% (0 duplicate records)
- **Data Types**: All columns properly formatted (datetime, numerical, categorical)
- **Data Range**: Realistic and validated ranges for all variables
- **Quality Status**: High - ready for customer segmentation, marketing campaign analysis, purchase behavior studies, demographic profiling, and time-series analysis

The cleaned dataset is now suitable for advanced analytics, machine learning models, and business intelligence applications, providing a solid foundation for data-driven marketing insights and decision-making.
