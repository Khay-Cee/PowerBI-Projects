# PowerBI-Projects
The Power BI project focused on cleaning and transforming retail sales data using Power Query. The goal of this project is to demonstrate data preparation and transformation skills in Power BI.

## Observations
The csv file was imported into power bi and the observations were:
1. Missing Values: 6 empty cells in 'Transaction_ID' column, 9 empty cells in 'Quantity' column, 9 empty cells in 'Unit_Price' column, 36 empty cells in 'Total_Sales' column, 36 empty cells in 'Customer_Satisfaction' column.

2. Inconsistencies: Different date formats in 'Date' column, there is inconsistent text case in the 'Payment_Method' column, mixed integers/string variables in 'Customer_Satisfaction' column.

## Data Cleaning Steps
1. Replaced N/A with null to get a proper estimate of missing values.('Unit_Price' column missing values increased by 4%)
2. Replaced 'good' in 'Customer_satisfaction' column with 3, and 'two'
3. Change types for columns namely:Unit_Price, Quantity, Customer_satisfaction
4. Transform payment method to 'capitalize each word'
5. Changed date format from hyphenated to US standard date format.
6. Removed rows with no ID.
7. Checked the distribution of the 'Unit_Price' column to determine how best I can deal with null values. The median is preferable because it isn’t affected by extreme values, giving a more accurate central estimate of unit prices. 
8. Replaced missing values in 'Total_Sales' with the median value.
9. Replaced missing values in 'Customer_satisfaction' with the mean value.
10. Replaced missing values in 'Quantity' with mean value

## Challenges:
1. Could not download data directly from classroom, hence went to "share with me" in my google drive and downloaded the data.
2. Changing the date format was tricky