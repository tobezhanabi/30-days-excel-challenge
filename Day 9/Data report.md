# Day 09 – Excel Data Quality Report
## Topic: Text Functions and Data Cleaning

### 1. Overview
Today's challenge focused on using Excel Text Functions to clean, standardize, extract, and transform text data.

The dataset contained customer orders with inconsistent text formatting, unwanted spaces, and customer names that needed to be separated into individual fields.

### 2. Dataset Overview
- Dataset: Customer Orders
- Records: 350 populated records
- Original columns: Order ID, Customer Name, Product Name, Quantity, Product Code.

### 3. Functions Practiced

| Excel Function | Purpose |
|---|---|
| UPPER() | Convert text to uppercase |
| PROPER() | Convert text to proper case |
| TRIM() | Remove unwanted spaces |
| MID() | Extract characters from a specific position |
| LEN() | Count characters in a text string |
| LEFT() | Extract characters from the beginning |
| RIGHT() | Extract characters from the end |
| FIND() | Locate a character or space |
| IF() | Apply conditional logic |
| ISNUMBER() | Check whether a result is numeric |

### 4. Data Cleaning Activities

**A. Text Standardization**
- Converted customer names to uppercase.
- Removed unwanted leading and trailing spaces from product names.
- Used proper case to standardize product names.

**B. Name Extraction**
- Separated customer names into First Name and Last Name columns.
- Identified customers with only one name.
- Used conditional logic to handle names without a space.

**C. Product Code Extraction**
- Extracted the five-character unique identifier from product codes.
- Removed the PRD- prefix using MID() and LEN().

**D. Text Length**
- Practiced counting characters in product names using LEN().

### 5. Data Quality Observations

The examination of the original dataset revealed:

- 129 product-name entries contained unwanted leading or trailing spaces.
- 37 customer records contained only one name.
- 3 duplicate customer-name entries were identified (not necessarily duplicate orders).
- Product names appeared in inconsistent capitalization.
- Order IDs were already uppercase.
- No duplicate Order IDs were identified among the 350 populated records.
- One trailing blank row existed in the worksheet.

### 6. Cleaning Results

The cleaned worksheet contained:
- Standardized customer-name formatting.
- Cleaned product names.
- Extracted first and last names.
- Extracted five-character product identifiers.
- Improved consistency for further analysis.

### 7. Skills Demonstrated

- Excel text manipulation.
- Data cleaning and standardization.
- Text extraction.
- Conditional formulas.
- Handling incomplete customer names.
- Preparing datasets for analysis.

### 8. Conclusion

Day 9 strengthened my understanding of Excel text functions and their practical application in data cleaning.

I learned how to transform inconsistent text into structured information that can be used for reporting and further analysis.

**Key takeaway:** Raw data is not always analysis-ready. Text functions help transform messy information into a more consistent and usable dataset.
