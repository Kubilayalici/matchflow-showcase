# MatchFlow

A Windows desktop tool that compares two Excel or CSV files and shows what does not match.

[Türkçe açıklama](README.tr.md)

![Results screen](images/5_results_english.png)

> This is a showcase repository. MatchFlow is closed source, so the code and the program are not published here. Screenshots and sample reports are real output from synthetic data.

## The problem

A stock list from the ERP and a warehouse count, orders and deliveries, CRM and accounting: two files that should agree, but do not. Checking them by hand is slow, and typical lookup formulas miss duplicate keys, lost leading zeros and numbers written in different formats.

## What it does

- Matches records by one or more key columns, even when the column names differ
- Compares text, numbers and dates, with absolute or percentage tolerance
- Separates matched, different, missing, duplicate and invalid records
- Shows how a value is read before comparing, so a wrong decimal separator is noticed early
- Warns when a result cannot be trusted, for example with formulas that were never calculated
- Writes an Excel report with charts, in Turkish or English
- Works offline and never changes the source files

## The Excel report

![Summary sheet, printed from Microsoft Excel](images/6_excel_report.png)

Open [the English sample report](sample/matchflow_report_en.xlsx); its source files are in [sample](sample).

## Tested

| Check | Result |
|---|---|
| Automated tests on Windows 11 | 667 passed, 95% coverage |
| Reports opened in Microsoft Excel | No repair message; figures equal to expectations written by hand |
| Excel row limit | 1,100,000 records split over two sheets, none lost |
| 100,000 rows per file, 8 columns | Comparison in about 4 s on a laptop on mains power, 9 s on battery |
| Text that looks like a formula | Stays text in the report |

Reading and writing large Excel files takes longer than the comparison itself: 100,000 rows needed about 10 s per file to read and 19 s to report.

## Built with

Python 3.12, pandas, NumPy, openpyxl, XlsxWriter, PySide6 (Qt), pytest, mypy, PyInstaller

## How it was made

I set the purpose, the scope and the decisions. The code was written with AI assistance (Claude), and each stage was reviewed with a second AI model (ChatGPT) before the next one began.

## Status

Release candidate 1.0.0-rc.1. The program is not for sale or download at the moment. I use it myself to offer Excel comparison and reconciliation as a service.

**Kubilay Alıcı**, industrial engineer · [GitHub profile](https://github.com/Kubilayalici)

© 2026 Kubilay Alıcı. All rights reserved.
