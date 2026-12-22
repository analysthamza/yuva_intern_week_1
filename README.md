# yuva_intern_week_1
yuva intern data analyst week 1: Excel analysis, formulas, pivot tables and charts
# Netflix Data Cleaning (Week 1)

Cleaning of the Netflix Movies and TV Shows dataset (Kaggle) to make it ready for analysis.

## Dataset
- 8,807 rows and 12 columns (6,131 movies and 2,676 TV shows)

## Cleaning results
| Measure | Before | After |
|---|---|---|
| Blank cells | 4,307 | 10 |
| Columns | 12 | 14 |
| Values in the wrong column | 3 | 0 |
| date_added format | Text | Date |

## What I fixed
- Checked for duplicate rows (none found)
- Removed extra spaces and commas
- Filled blank director, cast and country with "Unknown", and blank rating with "NR"
- Moved 3 durations from the rating column to the duration column
- Converted dates to dd-mm-yyyy
- Split duration into a number and a unit (2 new columns)

## Files
- `netflix_cleaned.xlsx`: raw data, cleaned data, change log, questions
- `Netflix_Cleaning_Report.docx`: report with before and after examples

## Tools
Microsoft Excel
