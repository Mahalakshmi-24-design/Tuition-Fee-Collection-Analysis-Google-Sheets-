# Tuition-Fee-Collection-Analysis-Google-Sheets-
Analysis of fee collection at a fictional tuition centre using Google Sheets: data cleaning, pending fees, collection %, pivot tables and a written finding.
Tuition Fee Collection Analysis
Project overview

BrightPath Tuition Centre (fictional) wanted to know why fee collection felt weak. I cleaned the fee records, calculated pending amounts and collection rates, and found which course and month needed attention.

The data is made-up practice data, not from a real business.

The question

Who has not paid, and which course is the problem?

What I did
Cleaned the data: removed a duplicate, fixed course names, and flagged a blank value instead of guessing
Calculated pending fees and the collection %
Labelled each payment as Paid, Partial, Unpaid or Check
Compared collection by month and by course
Built a pivot table and a chart
Tools used

Google Sheets: SUMIF, SUMIFS, COUNTIF, nested IF, XLOOKUP, pivot tables and charts

Key finding

Fee collection fell from 95.6% in October to 70.0% in December. English had the lowest collection (75.0%) and lost the most, about Rs 3,600. Three students had not paid in December and should be contacted first.

Files
Tuition_Fees_Project.xlsx: the full analysis
