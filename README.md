# world-happiness-report

Scrapes World Happiness Report scores and a country-to-continent list from Wikipedia, merges them into one dataset, and explores how happiness differs across continents and countries. The whole workflow is in one Jupyter notebook.

## What the notebook does

1. Scraping: fetches the list of countries by continent from Simple English Wikipedia with `requests` and `BeautifulSoup`, and reads the World Happiness Report table (the 2020 edition) from the English Wikipedia article with `pandas.read_html`.
2. Cleaning and merging: turns the continent lists into a country/continent table, renames columns, merges both tables on country and relabels entries scraped under "Other websites" as Oceania.
3. Output files: writes `country.csv`, `world_happiness_report.csv` and `final_dataset.csv` when the notebook is run.
4. Analysis and charts:
   - mean score per continent, shown as a pie chart
   - correlation heatmap between the report variables and the score
   - scatter plots of each variable against the score
   - top 3 and bottom 3 countries per continent
   - top 5 and bottom 5 countries overall
   - an interactive table of the final dataset

## Tech stack

- Python, Jupyter Notebook
- requests, BeautifulSoup (with lxml)
- pandas
- Plotly, Matplotlib, seaborn

## Files

- `world_happiness_report.ipynb`: scraping, merging and analysis

## Running it

Install the libraries listed above (including `lxml`) and run the notebook cells in order. The scraping cells depend on the current layout of the Wikipedia pages, so they may need adjusting if those pages have changed.
