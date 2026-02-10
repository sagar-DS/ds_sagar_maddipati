Requirements
- Make sure that you meet the requirements mentioned in requirements.txt

Setup Instructions

- Prerequisites: Python 3.8+ and pip.
- Run the analysis: Open Jupyter and run the notebooks top → bottom.
- Notes: csv_files/ contains raw and merged CSVs; outputs/ holds generated PNGs; ds_report.pdf contains the written insights.

Project structure
- 1_Loading_and_merging_data.ipynb
- 2_Analysing_the_data.ipynb
- csv_files/ (raw and merged CSVs; contains final_trading_data. csv, historical_data.csv, fear_greed_index.csv)
- outputs/ (PNG figures used in the report)
- ds_report.pdf
- requirements.txt

Notebook summaries
- 1_Loading_and_merging_data.ipynb — Loads raw CSVs (fear_greed_index.csv, historical_data.csv), parses and normalizes dates, aggregates trade-level data to daily per-account metrics, merges sentiment data, renames columns for analysis, and saves csv_files/final_trading_data.csv.
- 2_Analysing_the_data.ipynb — Loads csv_files/final_trading_data.csv, performs data checks, segments accounts (High/Low frequency; Profitable/Loss-making), computes pivot tables, and produces three visualizations saved in outputs/: average daily PnL by sentiment; trade frequency vs sentiment (scatter + trendline); avg aggressive trades by sentiment.


Report
- See ds_report.pdf for the written description of insights and actionable recommendations.


