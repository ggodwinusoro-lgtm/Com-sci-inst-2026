PR: Add World Cup 2026 RMarkdown report and output

This branch adds:
- report/worldcup-2026.Rmd — RMarkdown that scrapes/loads qualified-team data, enriches with World Bank indicators, and creates a summary table and four plots.
- data/README.md — notes on data sources, proxies, and limitations.

Notes:
- The Rmd uses `WDI::WDI()` to fetch recent demographic indicators; internet connection is required when knitting.
- The Rmd saves an enriched CSV to `data/worldcup-2026-qualified-enriched.csv` when run locally.

This change addresses issue #2 (World cup 2026).