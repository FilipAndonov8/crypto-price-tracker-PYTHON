# Automated Crypto Price Tracker — Web Scraping & Automation

## Overview
This project scrapes the live price of Bitcoin from CoinMarketCap and automatically logs it to a CSV file at regular intervals — building a simple, growing price history dataset without any manual data entry. It demonstrates web scraping combined with automation, turning a one-time scrape into a repeatable data collection tool.

## What It Does
1. **Scrapes** the current Bitcoin name and price from CoinMarketCap using `requests` and `BeautifulSoup`
2. **Cleans** the price data (removes the `$` symbol) and pairs it with a timestamp
3. **Logs** each result as a new row in a CSV file — appending to the file if it already exists, or creating it if it doesn't
4. **Automates** the process: wraps the scrape-and-log logic in a function (`automated_crypto_pull()`) that runs in a loop every 6 minutes (`time.sleep(360)`), building a continuously growing price history over time

## Tools Used
- **Python**: `requests`, `BeautifulSoup` (web scraping), `pandas` (data structuring/CSV export), `datetime` (timestamping), `time` and `os` (automation/file handling)

## Key Concepts Demonstrated
- Extracting specific elements from a live webpage by targeting HTML classes
- Building a repeatable, timestamped dataset from a one-off scrape
- Conditional file handling — appending to an existing CSV vs. creating a new one
- Using a loop with `time.sleep()` to automate repeated data collection over time

## How to Use
1. Open `Crypto_Price_Tracker.ipynb` in Jupyter
2. Run the cells to scrape a single current price, or run the final cell to start continuous automated logging every 6 minutes
3. Results are saved to a CSV with columns: Crypto Name, Price, and Timestamp

> **Note**: CoinMarketCap's HTML structure (specifically the CSS class names used to locate the price) can change over time, which may require updating the `find()` selectors if the scraper stops working.
