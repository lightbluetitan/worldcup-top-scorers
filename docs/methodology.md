# Methodology

This document describes the systematic process used to create the **World Cup Top Scorers: A Curated Dataset of Leading Goalscorers by Edition (1930-2026)** (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`).

## 1. Data Acquisition

The **32** records (`WC_1930` to `WC_2026` across **23** tournament editions) were compiled primarily from **Official FIFA Records** as the primary reference for tournament editions, hosts, leading goalscorers, and goal counts, supplemented by secondary football statistics and reference sources where additional verification or cross-checking was performed:

* [FIFA – Máximos goleadores en la historia del Mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/maximos-goleadores-historia-mundial) (Primary source)
* [FIFA – Fontaine, Mbappé, Ronaldo y los goleadores de la Copa Mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/fontaine-mbappe-ronaldo-goleadores-copa-mundial) (Primary source)
* [Transfermarkt – FIFA World Cup All-Time Top Goalscorers](https://www.transfermarkt.pe/weltmeisterschaft/ewigetorschuetzenliste/pokalwettbewerb/FIWC)
* [Wikipedia – List of FIFA World Cup top goalscorers](https://en-wikipedia-org.translate.goog/wiki/List_of_FIFA_World_Cup_top_goalscorers?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)

## 2. Data Curation and Normalization

To ensure data consistency and technical interoperability, the following criteria were applied:

* **English Metadata and Standardized Values:** Variable names (`edition_id`, `world_cup_year`, `host_country`, `top_scorer_name`, `national_team`, `goals_in_edition`) and standardized country, host, and team names are in English.
* **Header Standardization:** All variable names follow `snake_case` for consistent access across R, Python, and SQL.
* **ID and Edition Granularity:** The `edition_id` field uses the alphanumeric format `WC_1930` to `WC_2026`. When multiple players finished tied as leading goalscorers in a tournament edition (such as in `1962`, `1994`, and `2010`), each leading goalscorer is recorded as an individual row so that `edition_id` and `world_cup_year` repeat while preserving complete player-edition attribution.
* **Encoding:** The CSV file (`world_cup_top_scorers.csv`) was validated with **UTF-8 encoding (confidence = 1)** in R via `readr::guess_encoding()`, ensuring reliable cross-platform handling of special characters and diacritics across Windows, macOS, and Linux.

## 3. Quality Control (QA)

The final dataset underwent a multi-step validation process:

1. **Completeness Check:** Verified the presence of `32` records covering FIFA World Cup leading goalscorers across editions from `1930` to `2026` (`WC_1930` to `WC_2026`).
2. **Schema Validation:** Confirmed `6` variables (`edition_id`, `world_cup_year`, `host_country`, `top_scorer_name`, `national_team`, `goals_in_edition`) across both `.csv` and `.xlsx` formats (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`, sheet `world_cup_top_scorers`).
3. **Missing Value Check:** Confirmed `0` missing values (`NA` / `NaN`) across all `6` variables in the dataset.
4. **Cross-Source Validation:** Cross-checked tournament editions, host countries, leading goalscorers, national teams, and goal counts from official FIFA sources against secondary football reference sources.
5. **Encoding Verification:** Tested `world_cup_top_scorers.csv` using `readr::guess_encoding()` in R, confirming `UTF-8` encoding with `confidence = 1`.

## 4. Compatibility Testing

Both dataset formats (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`) were imported and verified in R and Python without errors or warnings:

* **R:** `readr::read_csv()` parses `world_cup_top_scorers.csv` as `32` rows and `6` columns (`chr` for `edition_id`, `host_country`, `top_scorer_name`, and `national_team`; `dbl` for `world_cup_year` and `goals_in_edition`), and `readxl::read_excel()` loads `world_cup_top_scorers.xlsx` cleanly.
* **Python:** Both `pandas.read_csv()` and `pandas.read_excel()` (sheet `world_cup_top_scorers`) import the dataset as `(32, 6)` DataFrames with `0` missing values.

## 5. Software and Tools

* **Data Processing:** Spreadsheet / CSV
* **Validation:** R (`readr`, `readxl`) and Python (`pandas`)
* **Documentation:** Markdown and Citation File Format (`CITATION.cff`)
* **Version Control & Archiving:** Git / GitHub (`worldcup-top-scorers`) and Zenodo