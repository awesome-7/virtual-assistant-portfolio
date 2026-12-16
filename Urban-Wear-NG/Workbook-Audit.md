# Urban Wear NG Portfolio Workbook Audit

Audit date: 16 December 2026  
Scope: All 11 Excel workbooks in this practice portfolio. Ten workbooks are covered by the automated cleanup workflow; Client Profile is included in the portfolio but is not modified by that workflow. The FAQ and response-template layouts and weekly report date alignment are included in the cleanup workflow.

## Portfolio assessment

Urban Wear NG demonstrates practical virtual-assistant tasks: customer records, inquiry handling, order tracking, follow-ups, scheduling, sales reporting, task coordination and customer communication. It is a simulated business. All names, contact details, orders and transactions are sample data, not paid client work.

## Completed cleanup

- Added filters and frozen header rows to key operational sheets.
- Removed unnecessary blank columns from Scheduling and Task Tracker.
- Standardised phone-number cells as text in Contact List, Scheduling and Order Management where applicable.
- Reviewed summary formulas in September Customer Order Tracker, Order Management and Sales Reports, and standardised the key formulas to the visible sample ranges.
- Aligned task due dates with the Weekly Task Report period (28 September to 4 October 2026).
- Improved the FAQ and customer-response reference-sheet layout with readable widths, wrapped text and clear headings.
- Preserved the original fictional practice records.

## Key figures checked from the sample data

### September Customer Order Tracker
- 8 orders in rows 3 to 10.
- 4 delivered, 3 pending and 1 cancelled.
- Total order value: ₦320,000.
- The main summary formulas already referenced the eight order rows correctly; the cleanup standardised the same ranges.

### Order Management
- 10 orders.
- Payment status: 8 paid and 2 pending.
- Order status: 2 awaiting payment, 3 processing, 2 shipped and 3 delivered.
- Total order value: ₦292,000.

### Sales Reports
- 10 orders and 14 units.
- Total sales: ₦292,000.
- Paid sales: ₦202,000.
- Pending sales: ₦90,000.
- Instagram is the most frequent channel in this sample, with 4 orders.

### Weekly Task Report
- 8 tasks: 3 completed, 1 in progress and 4 pending.
- Completion rate: 37.5%.
- Task dates have been aligned to the stated reporting week.

## Remaining recommendations

1. In a future enhancement, convert operational data ranges into native Excel Tables with structured references so new records automatically extend filters and formulas.
2. Add data validation dropdowns for Priority, Payment Status and Order Status where appropriate.
3. Consider a simple visual dashboard for sales and weekly task reporting.
4. Review all sample contact details before public sharing and retain the fictional-data disclaimer.
5. Keep README and project overview language clear that Urban Wear NG is a practice scenario.

## Integrity note

The cleanup was automated with openpyxl in GitHub Actions and committed to the repository. Formulas are set to recalculate when opened in Excel or a compatible spreadsheet application. The final CSV audit confirms the updated weekly dates and workbook sheet contents. GitHub Actions' successful run confirms the script completed and committed the files; it does not replace a final visual review in Excel or Google Sheets.
