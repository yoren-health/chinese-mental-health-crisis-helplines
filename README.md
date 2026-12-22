# Yoren Global Chinese-Language Mental Health Crisis Helpline Dataset

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25452614.svg)](https://doi.org/10.5281/zenodo.25452614)

A standalone, machine-readable public dataset of verified emergency numbers, mental health crisis helplines, and public urgent-care navigation pathways across multiple countries and regions, structured in Simplified Chinese with English metadata for overseas Chinese speakers, international students, student organisations, researchers, and public-interest developers.

* **Live Coverage & Counts:** Automatically computed at build time (`regionCount`, `entryCount`, `primarySourceCount`, `lastVerified`) inside [`crisis-helplines.json`](./crisis-helplines.json) and rendered live on [https://yoren.co/en/help-open-data/](https://yoren.co/en/help-open-data/)
* **Permanent Concept DOI (always resolves to latest release):** [https://doi.org/10.5281/zenodo.25452614](https://doi.org/10.5281/zenodo.25452614) (`10.5281/zenodo.25452614`)
* **License:** Creative Commons Attribution-ShareAlike 4.0 International (`CC BY-SA 4.0`)
* **Documentation & Live Portal:** [https://yoren.co/en/help-open-data/](https://yoren.co/en/help-open-data/)
* **Chinese Public Directory:** [https://yoren.co/help/](https://yoren.co/help/)

## Purpose and SDG 3 Alignment

Chinese-speaking international students, migrants, workers, and travellers living abroad often face acute navigation and language barriers during mental health crises. Many do not know local emergency short codes, 24/7 crisis lines, free telephone interpreter options, or how to access public urgent mental health services.

This dataset directly supports **UN Sustainable Development Goal 3 (Good Health and Well-Being)**, specifically Target 3.4 (promoting mental health and well-being and reducing premature mortality, including suicide prevention) and Target 3.8 (access to essential health-care services).

**Strict non-commercial scope:** Every record in `crisis-helplines.json` and `crisis-helplines.csv` documents verified public emergency, crisis, or public-system navigation pathways curated for Chinese speakers (including local lines with documented Chinese-language or free telephone interpreter access). No commercial services or paid listings are included.

## Files Included

| File | Format | Description |
| :--- | :--- | :--- |
| `crisis-helplines.json` | JSON (UTF-8) | Hierarchical dataset grouped by country/region (`urgent`, `now`, `ongoing` care layers plus optional region-level `chinese` guidance), with machine-computed totals (`regionCount`, `entryCount`, `primarySourceCount`, `lastVerified`), primary source URLs, and verification dates |
| `crisis-helplines.csv` | CSV (UTF-8) | Flat tabular export suitable for spreadsheets, R/Python analysis, and public-health integrations; contains one row per structured service entry (`urgent`, `now`, `ongoing`) plus optional region-level `chinese_support_note` rows where official Chinese-language or interpreter guidance is documented |
| `CITATION.cff` | CFF 1.2.0 | Standard machine-readable citation metadata with Zenodo Concept DOI |
| `.zenodo.json` | JSON | Zenodo / DataCite DOI archive metadata |
| `LICENSE` | Text | Full Creative Commons Attribution-ShareAlike 4.0 International legal code |

## Data Dictionary (`crisis-helplines.csv`)

| Column | Description |
| :--- | :--- |
| `cc`, `iso_alpha2` | Two-letter region code (`cn`, `uk`, `au`, etc.) and uppercase ISO alpha-2 code |
| `region_zh`, `region_en`, `group_zh` | Region name in Simplified Chinese, English, and geographic grouping |
| `checked_date` | Most recent primary-source verification date (`YYYY-MM-DD`) |
| `layer` | Care urgency or note layer: `urgent` (immediate emergency), `now` (24/7 crisis & immediate support), `ongoing` (public mental health navigation), or `chinese_support_note` (optional region-level official Chinese-language or free interpreter guidance) |
| `entry_name`, `who`, `area`, `when`, `lang`, `use` | Official service name (or `中文服务说明` for `chinese_support_note` rows), eligible audience, geographic scope, operating hours, available languages/interpreter access, and usage guidance |
| `phones`, `sms`, `urls`, `other_lines` | Verified phone numbers, SMS/text short codes, official web/chat URLs, and auxiliary channels |
| `source_title`, `source_url`, `extra_sources` | Primary official government, health-system, or crisis-organisation source titles and URLs |
| `region_page_url` | Corresponding public web page in the Yoren Chinese helpline directory (`https://yoren.co/help/<cc>/`) |

## Versioning and Live Updates

The canonical live exports at [`https://yoren.co/help/crisis-helplines.json`](https://yoren.co/help/crisis-helplines.json) and [`https://yoren.co/help/crisis-helplines.csv`](https://yoren.co/help/crisis-helplines.csv) are generated automatically from the single source of truth on each site build, with machine-computed totals stored in the JSON metadata header. Tagged GitHub releases in this repository archive stable snapshots to Zenodo under permanent DataCite DOIs.

## License and Scope

This dataset (`crisis-helplines.json` and `crisis-helplines.csv`) is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**. You may copy, redistribute, translate, adapt, and build upon this dataset for any purpose, including commercial and public-sector applications, provided you give appropriate credit, link to the license, indicate if changes were made, and distribute derivative datasets under the same `CC BY-SA 4.0` license.

This open license applies strictly to this crisis helpline open dataset and does not extend to separate sections of `yoren.co`.

## Citation

> Liu, J. (2026). *Yoren Global Chinese-Language Mental Health Crisis Helpline Dataset* [Data set]. Yoren (有人心理). https://doi.org/10.5281/zenodo.25452614 (CC BY-SA 4.0)

Use the Concept DOI `10.5281/zenodo.25452614` to cite the dataset as a living resource (always resolves to the latest Zenodo release), or cite a version-specific DOI (such as `10.5281/zenodo.25452615` for `v1.0.0`) when exact snapshot reproducibility is required.

## Maintainer

Maintained by **Yoren (有人心理)** ([https://yoren.co/en/](https://yoren.co/en/)). Yoren is a Supporting Organisation of HIFA (in official relations with WHO), listed on the UN Digital Cooperation Portal and the Mental Health Innovation Network (MHIN).

For corrections, outdated numbers, or data inquiries, please contact `service@yoren.co` or open an issue in this repository.
