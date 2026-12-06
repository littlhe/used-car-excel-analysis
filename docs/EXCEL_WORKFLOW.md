# Excel workflow and reproduction guide

## Review the completed workbook

Open the workbook in Excel, set calculation to Automatic if needed, and set the dashboard filters to All. Read Project Brief and Project Guide before interpreting the charts.

## Reproduce the analysis in Excel

1. Import `data/car_dekho_raw.csv` using Data > From Text/CSV. Preserve all eight columns and load the original records to a Raw Data sheet. Treat year, price and kilometres as numbers.
2. In a working copy, add the original CSV row number (the header is row 1). Keep this source row outside the duplicate comparison.
3. Use Data > Remove Duplicates with all eight original fields selected. Keep the first occurrence: 4,340 minus 763 equals 3,577. Do not deduplicate on vehicle name alone.
4. Trim and standardise text whitespace. Keep an audit mapping every removed source row to the retained row, as demonstrated in Cleaning Log.
5. Derive Brand from the first word of name, with Land Rover handled as a two-word label. Derive reference age from 2020 minus year.
6. Create age bands of 0–3, 4–7, 8–12 and 13+ years; kilometre bands of under 30,000, 30,000–59,999, 60,000–99,999 and 100,000+.
7. Build COUNTIFS and AVERAGEIFS summaries with the selected brand, fuel and transmission as criteria. Use All to include all categories. Handle empty selections without division errors.
8. Calculate median, correlations and inclusive quartiles for the full cleaned sample. Flag prices above Q3 + 1.5 × IQR for review and retain them.
9. Connect native Excel charts to the summary cells. Compare all category counts with the cleaned total before writing conclusions.

These steps describe the Excel analysis. The repository contains completed deliverables, not a one-click generation pipeline.

## Filter checks

| Selection | Expected record count |
| --- | ---: |
| All / All / All | 3,577 |
| Maruti / All / All | 1,072 |
| All / Electric / Automatic | 1 |

## Refreshing with additional data

Work in a copy. Preserve the original sample, repeat the cleaning and audit, expand the Cars table and all derived formula columns, and extend the bounded Analysis and Objective QA ranges. Add any new brands to the filter choices and summary rows. Recheck totals and formula errors. Update written answers, report, slides and preview images separately.

Changing the reference year also requires updating all narrative age-related findings. The existing 2020 reference is intentional for this historical sample.
