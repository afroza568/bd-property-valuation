# Raw data: source and collection record

| Item | Value |
|---|---|
| File | `data/raw/raw_data.xlsx` (sheet `Sheet1` = full export; `Sheet2` = the team's first manual tidy-up, not used by the code) |
| Source website | pbazaar.com, *Apartments for sale*: https://pbazaar.com/en/apartment-for-sale |
| Collected by | the project team, with the **Web Scraper** Chrome extension (webscraper.io) |
| Collection date | **2 December 2026**, scraping job started 18:14:34 UTC (3 Dec 2026, 00:14 Dhaka time). Read from the `web_scraper_order` column, which begins with the job's Unix timestamp `1796235274`. |
| Rows | 2,211 listing cards, all in Dhaka, 70 distinct areas |
| Fields kept | property ID, location (area, city), category, size (sqft), sale price, bedrooms, bathrooms, parking, thumbnail URL, source page |
| Not collected | advertiser names, phone numbers, e-mail, or any other personal data |

## How to collect again
* **Web Scraper extension:** import `scraper/webscraper_sitemap.json`, check each selector with *Element preview*, run *Scrape*, then export to `.xlsx` and save it as `data/raw/raw_data.xlsx`.
* **Python:** `python -m scraper.scrape_pbazaar --pages 1 200` writes `data/raw/raw_scraped_python.csv`. Clean it with `python -m ml.cleaning --input data/raw/raw_scraped_python.csv`.

## Price field
pbazaar labels every price "৳ /sft". Most sellers enter a price per square foot, but some type the **total** price into that box (for example "72,727.00৳" with no "/sft"). The cleaning step treats a value without "/sft", or any value of ৳150,000 or more, as a total price. Otherwise total price = price per sqft × size. "Negotiable" listings have no price and are excluded from training.

## Terms
The data is public listing information, used here only for an academic project. Scraping was low-volume (one request at a time with pauses). Check the site's terms before collecting more.
