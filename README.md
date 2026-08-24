# Hospital-Inventory-Data-Cleaning-and-Validation-with-Python
This project demonstrates a practical end-to-end data cleaning workflow using Python and Pandas to transform a raw hospital inventory dataset into a clean, structured, and analysis-ready dataset.
The dataset contained 5,846 records and 7 columns, including medicine descriptions, basic units, beginning balances, quantities received and dispensed, losses and adjustments, and physical ending balances. During the cleaning process, several data quality issues were identified, including invalid numeric entries, inconsistent data types, duplicate records, and poorly formatted column names.
## Data Cleaning Steps
1. Data Loading and Initial Exploration
The dataset was imported into Pandas and examined to understand its structure, dimensions, column names, data types, and general content.
2. Data Structure and Quality Assessment
The initial inspection revealed that all columns were stored as object data types, including columns containing inventory quantities that should be numeric.
dentification of Invalid Numeric Values
Each quantity-related column was tested using pd.to_numeric() to identify values that could not be converted into numbers. This uncovered several data-entry and character-substitution errors, including:
- o and O instead of 0
- i instead of 1
- I000 and i000 instead of 1000
- 20oo instead of 2000
- s instead of 5
- 0.S instead of 0.5
<img width="1255" height="483" alt="Image" src="https://github.com/user-attachments/assets/6b3a67ee-9b8b-46f9-b572-1ced593a9b82" />
4. Context-Based Data Correction
Rather than replacing invalid values blindly, the affected records were inspected alongside their related inventory fields. The surrounding values were used to validate the intended corrections before applying them.
5. Numeric Data Type Conversion
After correcting invalid entries, the inventory quantity columns were converted from text (object) to appropriate numeric data types, making them suitable for calculations and analysis.
6. Inventory Balance Validation
An inventory reconciliation check was performed using the business rule:
Expected Ending Balance = Beginning Balance + Quantity Received − Quantity Dispensed − Losses and Adjustments
The calculated expected balance was compared with the recorded physical ending balance to identify discrepancies. These validation columns were used for diagnostic purposes only and were removed from the final dataset to preserve the original business schema.
7. Duplicate Record Removal

Exact duplicate records were identified and removed. This reduced the dataset from:
- 5,846 raw records
- to 2,132 unique records
A final duplicate check confirmed that no duplicate records remained.

8. Column Name Standardisation
Trailing spaces were removed from column names to ensure consistency and prevent potential errors during analysis.
9. Final Data Quality Validation
The cleaned dataset was subjected to final quality checks to confirm:
- No missing values
- No duplicate records
- Correct column structure
- Numeric inventory quantity fields
- Clean and standardised column names
## Final Dataset
The final cleaned dataset contains:
- 2,132 rows
- 7 columns
- 0 missing values
- 0 duplicate records
<img width="1189" height="477" alt="image" src="https://github.com/user-attachments/assets/9dbfdc37-84cc-462b-81ea-d90653c23601" />
The resulting dataset is clean, structured, and ready for further inventory analysis, reporting, visualisation, or business intelligence applications.
## Tools Used
- Python
- Pandas

