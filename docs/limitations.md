# Limitations

This document outlines the known limitations of the **World Cup Top Scorers: A Curated Dataset of Leading Goalscorers by Edition (1930-2026)** (`world_cup_top_scorers.csv` and `world_cup_top_scorers.xlsx`) to ensure its proper use in research and development.

## 1. Scope of Coverage

This dataset is strictly limited to a **curated reference table of 32 records covering leading goalscorers by FIFA World Cup edition from 1930 to 2026** (`WC_1930` to `WC_2026` across **23** tournament editions) and the six variables defined in its schema (`edition_id`, `world_cup_year`, `host_country`, `top_scorer_name`, `national_team`, and `goals_in_edition`).
* It does NOT include match-by-match goal logs, minute-by-minute scoring timelines, penalty vs. open-play breakdowns, assists, Golden Boot tie-breaker criteria (such as assists or minutes played), player ages or club affiliations, or women's World Cup / youth tournament editions.
* It focuses exclusively on edition-level leading goalscorers rather than all-time career World Cup goalscorers or complete tournament rosters.
* Users requiring match-level event data, full tournament goal tables, or broader football statistics should consult official FIFA archives or specialized football databases.

## 2. Primary vs. Secondary Sources and Record Structure

While **Official FIFA Records** serve as the **primary source** for tournament editions, hosts, leading goalscorers, and goal counts, secondary football statistics and reference sources were consulted to cross-check and verify entries.
* Goal counts (`goals_in_edition`) reflect total goals credited to each leading goalscorer in that tournament edition rather than penalty-adjusted or expected-goal metrics.
* Because `32` records span `23` editions (`1930` to `2026`), editions with multiple players tied at the top of the scoring chart repeat `edition_id` and `world_cup_year` across separate rows (`1962`, `1994`, and `2010`) to preserve individual player-edition records.

## 3. Temporal Snapshot

The dataset reflects a curated snapshot compiled and validated for release `1.0.0` (**2026-11-27**) based on official FIFA records and secondary football reference sources.
* Any subsequent statistical revisions, historical clarifications, or future tournament editions beyond `2026` will be addressed in future versioned releases following Semantic Versioning conventions.

## 4. Standardization and Naming Conventions

Variable names (`snake_case`) and standardized host country and national team labels are written in English (`edition_id`, `world_cup_year`, `host_country`, `top_scorer_name`, `national_team`, `goals_in_edition`).
* Historical national team or host designations are represented consistently for each edition as standardized in the dataset, and multi-host editions are formatted cleanly as strings in `host_country`.
* Users requiring multi-language country labels, ISO country/FIFA trigrams, or alternative player name transliterations should apply their own mapping tables on top of this schema.

## 5. Non-Official Status

Although this dataset uses **Official FIFA Records** as its primary reference and is supplemented by secondary reference sources, this specific curated version is maintained as an independent curated dataset.
* It should be treated as a curated technical standardization for research, educational, and data science purposes, and not as an official publication or endorsement of FIFA or any of the secondary reference sources consulted.