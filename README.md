# World Cup Top Scorers: A Curated Dataset of Leading Goalscorers by Edition (1930-2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24617269.svg)](https://doi.org/10.5281/zenodo.24617269)

## Description

This **curated dataset** provides a structured and verified reference of **32 records** covering leading goalscorers by FIFA World Cup edition from **1930 to 2026** (`WC_1930` to `WC_2026` across **23 editions**), including edition identifier, tournament year, host country or co-hosting countries, top goalscorer name, national team, and goals scored in the edition. Official FIFA records serve as the primary reference, supplemented by secondary football statistics sources, with English variable names and standardized values.

Because multiple players can finish tied at the top of the scoring chart in a given edition (such as in `1962`, `1994`, and `2010`), the dataset includes one row per leading goalscorer per edition rather than collapsing tied players into a single entry, preserving complete player-edition attribution across all **32** rows.

The purpose of this resource is to serve as a **clean, reliable reference table** for researchers, data scientists, analysts, and practitioners working with historical FIFA World Cup goalscoring data across R, Python, and other analytical environments.

## Language and Encoding

To ensure maximum technical compatibility and international reach, this dataset follows these standards:
1. **Metadata and Values in English:** All variable names (column headers: `edition_id`, `world_cup_year`, `host_country`, `top_scorer_name`, `national_team`, `goals_in_edition`) and standardized data values are in English.
2. **Data Integrity:** The dataset contains `32` rows (`WC_1930` to `WC_2026`) and `6` columns with `0` missing values (`NA` / `NaN`) across all variables. `edition_id`, `host_country`, `top_scorer_name`, and `national_team` store character values, while `world_cup_year` and `goals_in_edition` store integer values.
3. **Encoding:** The CSV file (`world_cup_top_scorers.csv`) was validated in R using `readr::guess_encoding()`, which detected **UTF-8 encoding (confidence = 1)**, ensuring full cross-platform compatibility across Windows, macOS, and Linux without character corruption.
4. **Cross-Platform Compatibility (R and Python):** Both `.csv` and `.xlsx` formats (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`, sheet `world_cup_top_scorers`) were tested in R and Python without errors or warnings. In **R**, `readr::read_csv()` parses `world_cup_top_scorers.csv` as `32` rows and `6` columns (`chr` for `edition_id`, `host_country`, `top_scorer_name`, and `national_team`; `dbl` for `world_cup_year` and `goals_in_edition`), and `readxl::read_excel()` imports `world_cup_top_scorers.xlsx` cleanly. In **Python**, both `pandas.read_csv()` and `pandas.read_excel()` import the dataset as `(32, 6)` DataFrames with `0` missing values.

## Data Structure

The dataset is provided in `.csv` (`world_cup_top_scorers.csv`) and `.xlsx` (`world_cup_top_scorers.xlsx`) formats, containing the following variables:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `edition_id` | Character | Alphanumeric identifier for each FIFA World Cup tournament edition (Format: `WC_1930` to `WC_2026`). |
| `world_cup_year` | Integer | Calendar year in which the FIFA World Cup tournament edition took place. |
| `host_country` | Character | Country or co-hosting countries that hosted the FIFA World Cup edition in English. |
| `top_scorer_name` | Character | Full or commonly recognized name of the player who finished as top goalscorer (or tied for top goalscorer) in the tournament edition. |
| `national_team` | Character | National football team represented by the top goalscorer during that FIFA World Cup edition in English. |
| `goals_in_edition` | Integer | Total number of goals scored by the leading goalscorer during that specific FIFA World Cup edition. |

## Methodology and Quality

1. **Data Sources:** **Official FIFA records** serve as the **primary source** for tournament editions, hosts, leading goalscorers, and goal counts. Where additional verification or cross-checking was performed, secondary football statistics and reference sources were consulted:
   - [FIFA – Máximos goleadores en la historia del Mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/maximos-goleadores-historia-mundial) (Primary source)
   - [FIFA – Fontaine, Mbappé, Ronaldo y los goleadores de la Copa Mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/fontaine-mbappe-ronaldo-goleadores-copa-mundial) (Primary source)
   - [Transfermarkt – FIFA World Cup All-Time Top Goalscorers](https://www.transfermarkt.pe/weltmeisterschaft/ewigetorschuetzenliste/pokalwettbewerb/FIWC)
   - [Wikipedia – List of FIFA World Cup top goalscorers](https://en-wikipedia-org.translate.goog/wiki/List_of_FIFA_World_Cup_top_goalscorers?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)
2. **Critical Data Notes and Caveats:** Column names use `snake_case` for consistent access in R, Python, and SQL. Because the dataset contains `32` rows across `23` editions, `edition_id` and `world_cup_year` repeat when multiple players share the leading goalscorer spot in a tournament edition. Secondary reference sources are used strictly to cross-check and complement edition goalscorer details alongside official FIFA records.
3. **Interoperability:** Both `world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx` were verified in R and Python without errors. See *Language and Encoding, item 4* for full details.

## License

This dataset is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share and adapt the material as long as appropriate credit is given.

## Author

**Renzo Caceres Rossi**
* **ORCID:** [0009-0005-0744-854X](https://orcid.org/0009-0005-0744-854X)
* **GitHub:** [worldcup-top-scorers](https://github.com/lightbluetitan/worldcup-top-scorers)
