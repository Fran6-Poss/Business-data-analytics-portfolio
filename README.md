# Business Data Analytics Portfolio

A consolidated portfolio project bringing together practical work in MySQL, Python, Excel, and Power BI. The repository is organized as one portfolio with clearly separated modules because the supplied materials cover multiple datasets and business scenarios.

## Portfolio modules

### 1. Superstore Sales Analysis
The supplied Superstore workbook contains 9,994 records and 21 columns, covering orders from January 2014 through December 2017. The Python documentation explores:
- Data understanding and quality checks
- Missing values and duplicate checks
- Feature engineering (order year, order month, shipping days)
- KPIs: sales, profit, quantity, orders, customers, average order value and profit margin
- Monthly and annual sales/profit trends
- Category and sub-category performance
- Regional and customer-segment analysis
- Shipping analysis
- Discount and profit relationships
- Findings and business recommendations

The interactive correlation heatmap is included in `visuals/`.

### 2. Nigerian State Revenue and Population Analysis
This module brings together:
- `IGR_Data_2019-2022.xlsx`: state-level Internally Generated Revenue (IGR) data, with worksheets for 2019–2021 and 2022
- `Nigerian_States_Population_2006-2019.pbix`: Power BI report named for Nigerian state population over 2006–2019
- `Nigerian_States_Population_and_Geography.xlsx`: worksheets for population, landmass and geopolitical groupings

The population workbook includes fields for state, 2006 population, 2023 population, area and population density. The IGR workbook separates revenue categories and totals across its year sheets. The IGR and population files are related by Nigerian state context, but they have different time periods and measures. Any combined analysis should clearly document year alignment, state-name matching and source definitions before drawing conclusions.

### 3. MySQL Database Practice
The supplied MySQL PDF documents exercises involving:
- Database creation and selection
- DISTINCT queries
- User-defined functions
- Triggers
- Stored procedures
- ALTER TABLE operations
- User creation and privileges
- Customers, Orders and OrderDetails tables
- INNER JOIN, LEFT JOIN and RIGHT JOIN
- Backup and restore commands
- Database concepts and key constraints

These SQL exercises use example tables such as `Product`, `emp_data`, `Customers`, `Orders`, and `OrderDetails`. They are documented as a SQL skills module, not represented as queries already applied to the Superstore or Nigerian IGR data.

### 4. Excel Analysis and Dashboarding
The supplied Excel workbooks demonstrate:
- An HR dashboard workbook with charts and workforce views
- Excel practice covering Data Validation, SUMIF, Box Plots and VLOOKUP

These are separate Excel case-study/practice materials within the wider portfolio. They are not presented as Superstore or Nigerian IGR analysis.

### 5. Power BI
The Nigerian state population `.pbix` report is included in `nigerian-state-analysis/`. A separate Superstore Power BI dashboard has not been supplied.

## Repository structure

```text
business-data-analytics-portfolio/
├── README.md
├── .gitignore
├── data/
│   └── Python_final_project_data.xlsx
├── sql/
│   └── MySQL_Project_Exercises.pdf
├── python/
│   └── Python_Analysis_Documentation.pdf
├── powerbi/
│   └── (reserved for additional Power BI reports)
├── excel/
│   ├── HR_Excel_Dashboard.xlsx
│   └── Excel_Analysis_Exercises.xlsx
├── nigerian-state-analysis/
│   ├── IGR_Data_2019-2022.xlsx
│   ├── Nigerian_States_Population_2006-2019.pbix
│   └── Nigerian_States_Population_and_Geography.xlsx
├── visuals/
│   └── Superstore_Correlation_Heatmap.html
└── docs/
```

## Verified Superstore dataset summary

Calculated from the supplied Superstore workbook:
| Metric | Result |
|---|---:|
| Rows | 9,994 |
| Columns | 21 |
| Total sales | $2,297,200.86 |
| Total profit | $286,397.02 |
| Quantity sold | 37,873 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Profit margin (total profit / total sales) | 12.47% |
| Missing values | 0 |
| Exact duplicate rows | 0 |

## How to use the files

- Open the Excel workbooks with Microsoft Excel or a compatible spreadsheet application.
- Open `visuals/Superstore_Correlation_Heatmap.html` in a modern browser. It loads Plotly from a CDN, so an internet connection may be required.
- Open the `.pbix` report with Power BI Desktop.
- Review the PDF documents for the supplied Python and MySQL exercises.
- The original Python PDF references `Python_final_project_data.xlsx`; the dataset is stored in `data/` in this repository. Update the notebook/script path if you create a runnable version.

## Important publishing and security checks

Before making the repository public:
1. Confirm that you have permission to redistribute all datasets and workbooks.
2. Review the HR dashboard workbook and ensure it contains no confidential or personally identifying employee information.
3. Check the MySQL exercise PDF: it contains an example account and password (`newuser` / `1234`). Remove or replace these if they were ever used in a real database.
4. Do not upload real database passwords, API keys, connection strings, or private credentials.
5. Check files for hidden sheets, comments, metadata, and personal information.
6. Confirm the source and definitions of the IGR and population data. The available population workbook includes 2006 and 2023 values, while the PBIX filename references 2006–2019; document the exact periods used in the report rather than assuming they match.

## Current limitations

- No Superstore-specific Power BI `.pbix` file has been supplied.
- The Python work is supplied as a PDF documenting code and analysis; a runnable `.ipynb` notebook or `.py` script has not yet been supplied.
- The MySQL work is supplied as a PDF; an executable `.sql` script has not yet been supplied.
- No separate Superstore-specific Excel analysis workbook has been identified. The supplied Excel materials include an HR dashboard and Excel skills exercises.

## Suggested next improvements

- Add runnable `.sql` and `.ipynb` files.
- Add screenshots and a short description of the Nigerian population Power BI report.
- Add Superstore and IGR Power BI dashboards if available.
- Document exact data sources, time periods, transformations and metric definitions.
