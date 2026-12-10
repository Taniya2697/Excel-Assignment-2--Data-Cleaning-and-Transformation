# Excel-Assignment-2--Data-Cleaning-and-Transformation

This Assignment mainly focused on Data Cleaning and Transformation. The objective is to identify data quality issues, handle missing values, and transform raw data into a more accurate, consistent, and make it ready for analysis.

It handles the main concepts like :
1. Handling missing values
2. Correcting inconsistent data
3. Removing duplicates
4. Splitting and merging data
5. Number formatting
6. Conditional formatting

The Excel workbook used for assignment consists of :
Instructions : This sheet includes the assignment questions
Dataset : Raw dataset used for cleaning and transformation

**Handling Missing Values**

1. There are 3 missing values in the price column and I have imputed the missing values using the median price of the products
   and I got the Median value as 130 and filled the value using Find and replace method in all the blank areas
2. There were 4 missing values in the Category column and I have imputed the missing values by examining the product name and brand name
   and filled the details manually with more suitable data

   **Correcting inconsistent data**

1.  The Product Name column contains inconsistent capitalization, like laptop, smartphone and headphones. These can be standardized using
    Find and Replace Method
2.  The category "Electroni" is misspelled in multiple rows. It should be corrected to "Electronics" using Find and Replace Method

   **Removing Duplicates**

1.  I have identified three duplicate records by comparing all columns in the dataset. The duplicated records were Laptop Bag(Samsonite),
    Headphones(Bose), and Laptop(HP). Using Remove Duplicates feature under the Data tab, selected all columns to ensure that only completely
    identical rows were removed. Three duplicate records were removed, leaving 31 unique records.

   **Splitting and Merging Data**

1. The Product ID column is split into Manufacturing Date and country code using FlashFill technique
2. Brand Name and Product Name columns merged together using FlashFill and created a new column named Product Brand.

   **Number Formatting**

1. Formatted values using currency format.
2. Used date formatting to display dates in a consistent format.

  **Conditional Formatting**
1. Used cell highlighting rules to identify values based on specified conditions.
2. Used color-based formatting to make patterns and differences easier to identify.

   Thus, I have Cleaned and transformed the data which is ready for analysis


   
   
