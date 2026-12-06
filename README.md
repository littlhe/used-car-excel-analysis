# Used Car Market Analysis in Excel

An Excel portfolio project by **Prajyot Naik**, exploring how recorded used-car prices vary with brand, vehicle year, kilometres, fuel, transmission and ownership category.

The project turns 4,340 source records into a documented analysis of 3,577 retained records, with a duplicate audit, 20 answered questions and an interactive dashboard.

![Used-car dashboard showing filter controls and price comparisons](assets/dashboard.png)

## Business problem

How can a used-car dealer create consistent price benchmarks and identify listings that need closer review? This analysis supports comparable-vehicle checks using historical listing data. It does not estimate demand, profit or actual transaction prices.

## Open the project

1. Download [the Excel workbook](workbook/Used_Car_Analysis.xlsx) and open it in Microsoft Excel.
2. Read **Project Brief**, **Data Dictionary** and **Project Guide**.
3. Open **Dashboard** and change the amber Brand, Fuel and Transmission dropdowns.
4. Check the selected record count before interpreting averages. Return all three filters to **All** for the full sample.
5. Use **Analysis** and **Cleaned Data** to trace each result back to its records.

GitHub does not run the workbook's controls in its file preview. Download it to interact with the dashboard. No macros, Python installation or external data connection are required to use the completed workbook.

## Results

| Measure | Full-sample result |
| --- | ---: |
| Original records | 4,340 |
| Exact repeated rows removed | 763 |
| Retained records | 3,577 |
| Empty source cells | 0 |
| Mean recorded price | INR 4,73,913 |
| Median recorded price | INR 3,50,000 |
| Average kilometres | 69,251 |
| Derived brand labels | 29 |
| High-price review flags | 170 |

- **Maruti has the largest sample group:** 1,072 records. Listing frequency is not evidence of sales demand.
- **The mean exceeds the median:** higher-priced vehicles pull the average upward. Use both measures when describing a typical price.
- **Automatic listings have a higher average:** approximately INR 12.75 lakh versus INR 3.97 lakh for manual listings. Brand, model and age mix may explain part of the difference.
- **Price is negatively associated with reference age and kilometres:** correlations of -0.424 and -0.187 respectively. These are associations, not causal effects or a valuation model.

## Excel skills demonstrated

Excel Tables, sorting and filtering, data validation dropdowns, text extraction, IF-based bands, COUNTIFS, AVERAGEIFS, median, quartiles, correlation and charts.

The dashboard uses formula summaries and dropdowns. Native PivotTables and slicers are optional practice instructions in Project Guide; they are not built into the delivered dashboard.

## Workbook structure

| Sheet | Purpose |
| --- | --- |
| Dashboard | Four charts, three filters and selected-sample indicators |
| Analysis | Formula summaries feeding the dashboard |
| Cleaned Data | Retained records, source row references and derived fields |
| Raw Data | Original eight-column sample |
| Project Guide | Assumptions, controls, formula practice and refresh scope |
| Project Brief | Business problem, objectives and deliverables |
| Data Dictionary | Definitions of original and derived fields |
| Cleaning Log | Reconciliation and row-level duplicate audit |
| Objective QA | 14 factual questions, answers and evidence |
| Subjective QA | Six interpretive questions and qualified recommendations |

## Files

| Location | Contents |
| --- | --- |
| [workbook](workbook/) | Completed Excel analysis |
| [reports](reports/) | Detailed Word report and 16-slide presentation |
| [assets](assets/) | Dashboard previews |
| [data](data/) | Original CSV and provenance notes |
| [docs](docs/) | Excel workflow, validation notes and upload guide |

## Method and limitations

Retain the first occurrence of each identical eight-field record, preserve raw data, clean text, derive brand and analysis bands, and summarise the retained sample. The Cleaning Log links each removed row to its retained source row. High-price flags use Q3 + 1.5 × IQR; flagged rows remain in the analysis.

- INR is a documented working assumption; the supplied CSV has no currency metadata.
- Reference age is **2020 minus vehicle year**, not the vehicle's current age. Listing dates are unavailable.
- Without listing IDs, identical records might represent distinct vehicles. Duplicate removal is a project assumption.
- Prices are recorded listing values, not verified completed sales. Location, condition, margin and time-to-sale are unavailable.
- Small categories need caution: Electric contains one retained record.
- The workbook uses bounded formula ranges. Appending data requires updating those ranges and category lists; see the [Excel workflow](docs/EXCEL_WORKFLOW.md).
- Reports and preview images describe the full-sample snapshot; they do not update when dashboard filters change.

## Documentation

- [Detailed report](reports/Used_Car_Analysis_Report.docx)
- [Presentation](reports/Used_Car_Analysis_Presentation.pptx)
- [Excel workflow](docs/EXCEL_WORKFLOW.md)
- [Validation and known limitations](docs/VALIDATION.md)
- [Dataset provenance](data/README.md)
- [GitHub upload instructions](docs/GITHUB_UPLOAD.md)

## Attribution

The analysis uses the supplied CarDekho CSV. A public mirror is recorded in the workbook and [data notes](data/README.md). Dataset redistribution terms have not been independently verified; no open-source licence is asserted for the third-party data. See [NOTICE.md](NOTICE.md).

Project documentation and packaging were prepared with AI assistance. The Excel formulas and row-level audit are available for review and learning.
