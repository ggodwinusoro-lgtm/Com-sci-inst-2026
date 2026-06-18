# Data sources and notes

This folder contains notes about the data used for the World Cup 2026 report.

- Primary intended source for teams: Wikipedia — https://en.wikipedia.org/wiki/2026_FIFA_World_Cup
- Demographic enrichment: World Bank (via the R WDI package). Indicators used:
  - SP.POP.TOTL — Total population
  - SP.POP.0014.TO.ZS — Population ages 0-14 (% of total)

Proxy for "children's participation": when squad-level player age data are not available, the report uses the percent of population aged 0-14 as a demographic proxy. If/when official squad lists are published, the RMarkdown can be extended to scrape those pages and compute proportion of players aged <= 21.

License and scraping notes:
- The Wikipedia content is available under CC BY-SA; attribute Wikipedia when publishing derived work.
- World Bank data are open and usable for this purpose.

If you want me to include the scraped CSV or to attempt to fetch squads from individual team pages, tell me and I will add the scraping script and include stored copies under data/raw/ (not committed here unless requested).