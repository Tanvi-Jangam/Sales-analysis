# Sales Analysis | Customer Analytics & RFM Segmentation

An end-to-end data analytics portfolio project using SQL Server, Python (pandas), Jupyter Notebook, Excel and Power BI. The project transforms retail transactions into customer segments and an interactive business intelligence report.

**Project context:** IKEA Gifting is the case-study branding. The underlying data is the UCI Machine Learning Repository's Online Retail II dataset, not proprietary IKEA sales data.

## Business objectives

- Identify high-value customers and their revenue contribution.
- Analyze purchasing behavior using recency, frequency and monetary value (RFM).
- Flag customers with more than 90 days of inactivity.
- Support targeted retention and customer engagement decisions through Power BI.

## Tools and workflow

| Stage | Tool | Work performed |
| --- | --- | --- |
| Data preparation | SQL Server | Combine two yearly tables, convert data types, check data quality and remove exact duplicates |
| Customer analytics | Python / Jupyter | Filter transactions, calculate customer-level RFM metrics, assign segments and flag inactivity |
| Data export | Excel | Generate an analysis-ready transaction workbook with customer segment attributes |
| Visualization | Power BI | Present sales performance, customer behavior and segmentation |

## RFM methodology

The notebook retains transactions with a known customer ID and positive quantity, then calculates:

| Metric | Definition |
| --- | --- |
| Recency | Days since the customer's latest invoice, measured on 10 December 2011 |
| Frequency | Number of distinct invoices |
| Monetary | Sum of quantity multiplied by unit price |

Each metric is scored using quintiles. Higher scores indicate more recent purchases, more frequent purchases or greater monetary contribution. Customers are assigned to six segments using rule-based scoring. The inactivity flag is set when recency exceeds 90 days; it is not a predictive churn model.

## Customer segmentation and potential business actions

| Segment | Interpretation | Suggested action |
| --- | --- | --- |
| Champions | High recency, frequency and monetary scores | Reward loyalty and offer relevant benefits |
| Loyal | Relatively recent and frequent purchasers | Encourage repeat purchases |
| At Risk | Less recent but historically frequent purchasers | Prioritize re-engagement |
| New | Recent customers with lower frequency scores | Encourage a second purchase |
| Needs Attention | Moderate recency and lower frequency | Test targeted engagement |
| Lost | Remaining customers after the other rules | Assess low-cost win-back opportunities |

These are proposed business actions based on the segmentation logic, not measured campaign outcomes.

## Project files

| File | Purpose |
| --- | --- |
| [Data documentation](data/README.md) | Dataset sources and extraction instructions |
| [SQL script](sql/sales_analysis.sql) | Data preparation and quality checks |
| [Python notebook](python/rfm_segmentation.ipynb) | RFM scoring and customer segmentation |
| [Python dependencies](python/requirements.txt) | Required data-processing libraries |
| [Power BI report](powerbi/Sales_Analysis.pbix) | Downloadable interactive report |
| [Power BI theme](powerbi/IKEA_Project_Theme.json) | Report color palette and formatting |

```text
Sales-analysis/
├── data/
│   ├── README.md
│   ├── online_retail_ii_source.zip
│   └── retail_cleaned_data.zip
├── python/
│   ├── rfm_segmentation.ipynb
│   └── requirements.txt
├── sql/
│   └── sales_analysis.sql
├── powerbi/
│   ├── Sales_Analysis.pbix
│   └── IKEA_Project_Theme.json
├── .gitignore
└── README.md
```

## Reproduce the analysis

### SQL Server

Extract the source archive and import the two source CSVs into SQL Server as `dbo.[Year 2009-2010]` and `dbo.[Year 2010-2011]`. Create or select the project database as appropriate before running the remaining statements in [sales_analysis.sql](sql/sales_analysis.sql). The script creates the combined and cleaned tables; it is intended for a fresh database setup.

### Python / Jupyter Notebook

1. Extract `data/retail_cleaned_data.zip` into `data/` so that `data/RetailCleaned.csv` exists.
2. From the repository root, install the dependencies:

   ```bash
   python -m pip install -r python/requirements.txt
   ```

3. In Jupyter, open `python/rfm_segmentation.ipynb` with the notebook's working directory set to `python/`.
4. Run the cells in order. The notebook exports `data/EcommerceDashboardData.xlsx`.

### Power BI

Download [Sales_Analysis.pbix](powerbi/Sales_Analysis.pbix) and open it in Power BI Desktop. To refresh the report on a different computer, update its data-source settings to point to the regenerated Excel workbook if required. The report is a downloadable file rather than a live web dashboard.

## Data and limitations

- The source data covers historical retail transactions. It is not evidence of IKEA's actual operations.
- The notebook excludes transactions with missing customer IDs or non-positive quantities; its monetary measures therefore describe the retained transactions rather than all original transactions.
- RFM segments and the 90-day threshold are rule-based historical indicators, not predictions of churn.
- Large data files are stored as ZIP archives; the derived Excel workbook can be regenerated using the included notebook.
- Source: Online Retail II, UCI Machine Learning Repository. Review its attribution and redistribution terms when reusing the data.
