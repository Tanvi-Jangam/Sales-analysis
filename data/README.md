# Data documentation

## Dataset

Online Retail II, sourced from the UCI Machine Learning Repository. The project uses two years of historical online retail transactions (December 2009–December 2011).

- [online_retail_ii_source.zip](online_retail_ii_source.zip): original two-part source dataset as supplied with this project.
- [retail_cleaned_data.zip](retail_cleaned_data.zip): deduplicated transaction CSV produced by the SQL preparation stage.

## How to use

1. Extract `retail_cleaned_data.zip` in this folder to create `RetailCleaned.csv`.
2. Run the [RFM notebook](../python/rfm_segmentation.ipynb) from its own directory.
3. The notebook exports `EcommerceDashboardData.xlsx` to this folder.

The cleaned CSV has no column header. The notebook assigns nine columns: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer_ID, Country and SourceSheet.

The generated Excel workbook is omitted because it is large and can be recreated. The archives retain the supplied transaction data; review source attribution and redistribution terms before republishing.
