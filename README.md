# Amazon Sales Data India — Data Cleaning & Preparation

## Project overview
This project prepares the provided **Amazon Sales Data India** Excel dataset for analysis using Python and Pandas.

## Dataset
- Source file included: `Amazon_Sales_Raw.xlsx` (provided dataset)
- Shape before cleaning: **10,000 rows × 13 columns**
- Output: `Amazon_Sales_Cleaned.csv`

## Data quality checks
The raw dataset was inspected for:
- Missing values
- Exact duplicate rows
- Data types
- Invalid date/numeric values
- Leading/trailing whitespace in text fields

## Cleaning steps performed
1. Loaded the Excel dataset with Pandas.
2. Trimmed leading/trailing whitespace from text columns.
3. Converted `Order_Date` to a datetime data type using safe parsing (`errors='coerce'`).
4. Converted `Quantity`, `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, and `Profit_INR` to numeric data types.
5. Removed exact duplicate rows (if any were found).
6. Exported the prepared data as `Amazon_Sales_Cleaned.csv`.
7. Generated `Data_Quality_Report.csv` to compare types and missing-value counts before and after preparation.

## Findings for this dataset
- Missing values in the raw file: **0**
- Exact duplicate rows in the raw file: **0**
- The `Order_Date` column was stored as text/object and is converted to datetime.
- The listed numeric columns were already numeric; they are explicitly validated and converted.
- No rows were removed for duplicates because none were present.

**Note:** This report describes actual checks and transformations. No missing values or duplicates are falsely claimed as removed.

## Tools
- Python
- Pandas
- Jupyter Notebook

## How to run
1. Install dependencies: `pip install pandas openpyxl jupyter`
2. Open `Amazon_Sales_Cleaning.ipynb` in Jupyter Notebook.
3. Run the notebook cells from top to bottom.

## Repository structure
```text
Amazon_Sales_Data_Cleaning_Project/
├── Amazon_Sales_Raw.xlsx
├── Amazon_Sales_Cleaning.ipynb
├── Amazon_Sales_Cleaned.csv
├── Data_Quality_Report.csv
└── README.md
```
