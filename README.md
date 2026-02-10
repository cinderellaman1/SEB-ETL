# ECB Euro FX Reference Rates ETL

## Description
A simple ETL pipeline that extracts ECB Euro foreign exchange reference rates,
transforms the data, and loads it into an HTML table.

## Steps
1. **Extract**: Reads `eurofxref.csv` (daily) and `eurofxref-hist.csv` (historical) from ECB data.
2. **Transform**: Filters USD, SEK, GBP, JPY — computes historical mean rates.
3. **Load**: Outputs `exchange_rates.html` with Currency Code, Rate, and Mean Historical Rate.

## Dependencies
- pandas >= 2.0.0

Install with:
```
pip install -r requirements.txt
```

## AI Tools
Some help in this solution was taken by using claude code. An error was fixed with gemini in the google colab. 
