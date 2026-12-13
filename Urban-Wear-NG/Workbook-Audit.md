# Urban Wear NG Portfolio Workbook Audit

Audit date: 13 December 2026  
Scope: 12 Excel workbooks in the Urban-Wear-NG folder. The audit inspected sheet structure and sample records. All records should remain clearly labelled as fictional practice data.

## Overall assessment

The portfolio demonstrates a useful range of virtual-assistant tasks: customer records, inquiry handling, order tracking, follow-ups, scheduling, sales reporting and task reporting. The underlying examples are suitable for a practice portfolio, but several spreadsheets need cleanup before being presented as polished client-ready work.

## Issues found

### 1. September-Customer-Order-Tracker.xlsx: incorrect summary formulas
- The data table contains 8 orders in rows 2 to 9, but the summary formulas start at row 3 and therefore omit the first order.
- The delivered-count formula uses F3:F10 and returns 3, although the visible order records show 4 delivered orders.
- The total-value formula uses G3:G10 and omits the first order. The visible order amounts add up to ₦320,000.
- Correct formulas for the current layout should use rows 2 to 9, for example =COUNTIF(F2:F9,"Delivered") and =SUM(G2:G9). Keep summary formulas outside the order table.

### 2. Order-Management.xlsx: oversized formatted ranges
- The order tracker has 10 populated orders, but the worksheet is formatted as if it contains roughly 1,000 rows. The customer follow-up sheet also has only 8 records.
- This creates unnecessary blank space and makes the workbook look unfinished.
- Keep the data table compact, apply filters to the actual header row, and allow new rows to be added when needed.
- The order summary currently shows the correct visible status counts: 2 awaiting payment, 3 processing, 2 shipped and 3 delivered. Paid orders are 8 and pending payments are 2.
- The current order data totals ₦292,000 across 10 orders. Ensure the summary formulas cover the actual table and expand automatically as new orders are added.

### 3. Scheduling.xlsx: excess blank columns
- The main Schedule sheet has 10 meaningful fields, but the used range extends far beyond column J because of blank formatted columns.
- Remove unused columns after Notes, apply a filter to the schedule header, and freeze the header row.
- The Weekly schedule sheet is a useful separate weekly view and should be retained.

### 4. Customer-FAQ.xlsx and Customer-Response-Templates.xlsx: presentation
- These are written reference documents rather than conventional data tables.
- The content is useful, but it is spread across rows with many empty cells. Format each as a clean two-column or clearly separated question/answer and template layout.
- Keep the practice-data disclaimer visible.

### 5. Task-Tracker.xlsx: stray blank column
- The task table has eight meaningful fields, but the sheet contains an extra blank column after Notes.
- Remove the unused column and apply a filter and freeze panes to the actual header row.

### 6. Customer-Inquiry-Tracker.xlsx
- The tracker has seven useful fields and eight sample inquiries.
- Apply consistent date formatting, filters, freeze panes and controlled values for Priority and Status.
- Distinguish open inquiries from responded and resolved inquiries using consistent status wording.

### 7. Weekly-Task-Report.xlsx
- The report shows 8 tasks: 3 completed, 1 in progress and 4 pending. The completion rate formula is 3/8, or 37.5%.
- Improve the layout by presenting the summary metrics as a compact dashboard and keeping the detailed task list in a separate, clearly headed table.
- Make sure the reporting period matches the task dates or explain that the dates are illustrative.

### 8. Sales-Reports.xlsx
- The 10-row sales report is internally consistent with the order sample: 14 units, ₦292,000 total sales, ₦202,000 paid sales and ₦90,000 pending sales.
- The summary formula uses a very large range. Prefer an Excel Table and structured references so the report grows automatically.
- The current channel label Instagram is the most frequent channel in the sample, with 4 of 10 orders.

### 9. Contact-List.xlsx and Client-Profile.xlsx
- Both contain useful sample information and are clearly labelled as practice data.
- Standardise phone numbers as text so leading zeros and country codes are not lost.
- Keep the fictional-data disclaimer in both workbooks.

## Recommended order of fixes

1. Correct the September order tracker formulas first because they currently produce an incorrect summary.
2. Clean the excess blank rows and columns in Order Management, Scheduling and Task Tracker.
3. Convert operational data ranges into Excel Tables with filters and clear headers.
4. Standardise date, phone-number and currency formats across all workbooks.
5. Improve the FAQ and response-template layouts.
6. Add a short README or project overview that explains that Urban Wear NG is a simulated business and all records are fictional.

## Integrity note

This audit is based on the workbook contents retrieved from the repository. It identifies recommended corrections but does not claim that the original Excel files have already been edited. No sample customer records have been treated as real client work.
