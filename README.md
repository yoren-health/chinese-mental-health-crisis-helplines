# Yoren Global Chinese-Language Mental Health Crisis Helpline Dataset

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

A standalone, machine-readable public dataset of verified emergency numbers, mental health crisis helplines, and public urgent-care navigation pathways across **33 countries and regions**, structured in Simplified Chinese with English metadata for overseas Chinese speakers, international students, student organisations, researchers, and public-interest developers.

* **Coverage:** 33 countries and regions (China, North America, Europe, Oceania, Asia)
* **Records:** 156 verified public emergency, crisis, and public-system navigation entries
* **Verification:** 146 official primary sources (latest verification: `2026-09-26`)
* **License:** Creative Commons Attribution-ShareAlike 4.0 International (`CC BY-SA 4.0`)
* **Version:** `1.0.0`
* **Documentation & Live Portal:** [https://yoren.co/en/help-open-data/](https://yoren.co/en/help-open-data/)
* **Chinese Public Directory:** [https://yoren.co/help/](https://yoren.co/help/)

## Purpose and SDG 3 Alignment

Chinese-speaking international students, migrants, workers, and travellers living abroad often face acute navigation and language barriers during mental health crises. Many do not know local emergency short codes, 24/7 crisis lines, free telephone interpreter options, or how to access public urgent mental health services.

This dataset directly supports **UN Sustainable Development Goal 3 (Good Health and Well-Being)**, specifically Target 3.4 (promoting mental health and well-being and reducing premature mortality, including suicide prevention) and Target 3.8 (access to essential health-care services).

**Strict non-commercial scope:** Every record in `crisis-helplines.json` and `crisis-helplines.csv` is strictly public emergency, crisis, or public-system navigation data. No commercial services or paid listings are included.

## Files Included

| File | Format | Description |
| :--- | :--- | :--- |
| `crisis-helplines.json` | JSON (UTF-8) | Hierarchical dataset grouped by 33 regions (`urgent`, `now`, `ongoing` three-layer care pathways) with full source URLs and verification dates |
| `crisis-helplines.csv` | CSV (UTF-8) | Flat tabular export (156 rows + header) suitable for spreadsheets, R/Python analysis, and public-health integrations |
| `CITATION.cff` | CFF 1.2.0 | Standard machine-readable citation metadata |
| `.zenodo.json` | JSON | Zenodo / DataCite DOI archive metadata |
| `LICENSE` | Text | Full Creative Commons Attribution-ShareAlike 4.0 International legal code |

## Data Dictionary (`crisis-helplines.csv`)

| Column | Description |
| :--- | :--- |
| `cc`, `iso_alpha2` | Two-letter region code (`cn`, `uk`, `au`, etc.) and uppercase ISO alpha-2 code |
| `region_zh`, `region_en`, `group_zh` | Region name in Simplified Chinese, English, and geographic grouping |
| `checked_date` | Most recent primary-source verification date (`YYYY-MM-DD`) |
| `layer` | Care urgency layer: `urgent` (immediate emergency), `now` (24/7 crisis & immediate support), or `ongoing` (public mental health navigation) |
| `entry_name`, `who`, `area`, `when`, `lang`, `use` | Official service name, eligible audience, geographic scope, operating hours, available languages/interpreter access, and usage guidance |
| `phones`, `sms`, `urls`, `other_lines` | Verified phone numbers, SMS/text short codes, official web/chat URLs, and auxiliary channels |
| `source_title`, `source_url`, `extra_sources` | Primary official government, health-system, or crisis-organisation source titles and URLs |
| `region_page_url` | Corresponding public web page in the Yoren Chinese helpline directory (`https://yoren.co/help/<cc>/`) |

## License and Scope

This dataset (`crisis-helplines.json` and `crisis-helplines.csv`) is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**. You may copy, redistribute, translate, adapt, and build upon this dataset for any purpose, including commercial and public-sector applications, provided you give appropriate credit, link to the license, indicate if changes were made, and distribute derivative datasets under the same `CC BY-SA 4.0` license.

This open license applies strictly to this crisis helpline open dataset and does not extend to separate sections of `yoren.co`.

## Citation

> Liu, J. (2026). *Yoren Global Chinese-Language Mental Health Crisis Helpline Dataset* (Version 1.0.0) [Data set]. Yoren (有人心理). https://yoren.co/en/help-open-data/

## Maintainer

Maintained by **Yoren (有人心理)** ([https://yoren.co/en/](https://yoren.co/en/)). Yoren is a Supporting Organisation of HIFA (in official relations with WHO), listed on the UN Digital Cooperation Portal and the Mental Health Innovation Network (MHIN).

For corrections, outdated numbers, or data inquiries, please contact `service@yoren.co` or open an issue in this repository.
