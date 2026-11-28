# Data Sources

This document outlines the primary and secondary sources used to compile, validate, and curate the **World Cup Top Scorers: A Curated Dataset of Leading Goalscorers by Edition (1930-2026)** (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`).

## 1. Primary Source

The **32** records (`WC_1930` to `WC_2026` across **23** tournament editions), along with edition years, host countries, leading goalscorer names, national teams, and goal counts, were compiled primarily from **Official FIFA Records**:

* **FIFA – Máximos goleadores en la historia del Mundial**
  * **Description:** Primary official source from FIFA providing historical records of leading goalscorers across FIFA World Cup tournament editions.
  * **URL:** [https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/maximos-goleadores-historia-mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/maximos-goleadores-historia-mundial)

* **FIFA – Fontaine, Mbappé, Ronaldo y los goleadores de la Copa Mundial**
  * **Description:** Primary official FIFA editorial and statistical reference detailing top goalscorers by edition and single-tournament scoring records.
  * **URL:** [https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/fontaine-mbappe-ronaldo-goleadores-copa-mundial](https://www.fifa.com/es/tournaments/mens/worldcup/canadamexicousa2026/articles/fontaine-mbappe-ronaldo-goleadores-copa-mundial)

### Specific Source Notes on Record Count and Scope

* **Record count (`32` records vs. `23` editions):** While the dataset spans `23` FIFA World Cup tournament editions from `1930` to `2026`, it contains `32` records because multiple players finished tied as leading goalscorers in certain editions (such as `1962`, `1994`, and `2010`), and each leading goalscorer is recorded as an individual row to preserve complete player-edition attribution.

## 2. Secondary Sources

Where additional verification or cross-checking of historical goal counts, player names, or tournament details was performed, the following secondary reference sources were consulted:

* **Transfermarkt – FIFA World Cup All-Time Top Goalscorers**
  * **Description:** Secondary football statistics database consulted to cross-check and verify goalscorer counts and national team attributions across World Cup editions.
  * **URL:** [https://www.transfermarkt.pe/weltmeisterschaft/ewigetorschuetzenliste/pokalwettbewerb/FIWC](https://www.transfermarkt.pe/weltmeisterschaft/ewigetorschuetzenliste/pokalwettbewerb/FIWC)

* **Wikipedia – List of FIFA World Cup top goalscorers**
  * **Description:** Secondary reference table consulted to cross-check edition-by-edition top goalscorers, co-hosts, and tied goalscoring records.
  * **URL:** [https://en-wikipedia-org.translate.goog/wiki/List_of_FIFA_World_Cup_top_goalscorers?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc](https://en-wikipedia-org.translate.goog/wiki/List_of_FIFA_World_Cup_top_goalscorers?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)

## 3. Access Date

All primary and secondary sources were consulted and validated during **November 2026** (release `1.0.0` dated **2026-11-27**).

## 4. Citation of Sources

When using this dataset, users are encouraged to acknowledge both this curated version and the primary and secondary sources consulted:

> *Data compiled primarily from Official FIFA Records, supplemented by secondary reference sources (Transfermarkt and Wikipedia) for cross-checking and verification, curated and standardized by Renzo Caceres Rossi.*

For academic purposes, please cite this curated version using the DOI and metadata provided in the `CITATION.cff` file included in this repository.
