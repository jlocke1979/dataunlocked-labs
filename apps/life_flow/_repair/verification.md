# Repair C — Life Flow year check

Branch review note. The DataUnlocked homepage was not edited. Files under `assignments/` were not edited.

## Year discrepancy

`scene1_need_over_time.js` subtitled the all-organs chart “2021 had a noticeable decrease” and annotated the same series at `year: 2020` with the text “2020 dip.”

The chart reads `app/data/optn_transplants_clean.csv`, All Donor Types and All Organs, with `year <= 2025`.

| Year | Transplants in the show file |
| --- | --- |
| 2019 | 39,719 |
| 2020 | 39,036 |
| 2021 | 41,356 |
| 2025 | 49,065 |

2020 is the only decrease in that recent run. 2021 rises.

## Official totals

The subtitle stays “2020 had a noticeable decrease, while accelerating rapidly after.” The chart annotation was already “2020 dip.” `optn_transplants_clean.csv` was not edited. Neither were the assignment copies of that file.

The show file has no stored retrieval date. `DATA_DICTIONARY.txt` describes it as a reshaped OPTN national-data export. Later official releases are below.

| Year | Show file | Later official total | Difference | Source |
| --- | --- | --- | --- | --- |
| 2019 | 39,719 | 39,719 | 0 | HHS Report to Congress, Table 1 |
| 2020 | 39,036 | 39,036 | 0 | HHS Report to Congress, Table 1 |
| 2021 | 41,356 | 41,354 | +2 in the file | HHS Report to Congress, Table 1 |
| 2025 | 49,065 | 49,064 | +1 in the file | UNOS, 28 January 2026 |
| 2025 kidney | 27,574 | 27,573 | +1 in the file | UNOS, 28 January 2026 |

Sources and reporting dates:

- U.S. Department of Health and Human Services, *2020–2021 Scientific and Clinical Status of Organ Transplantation*, Table 1. The table note says the figures are based on OPTN data available as of December 31, 2022. The report says transplants decreased 1.7 percent in 2020 from 2019 and increased about 5.9 percent in 2021. https://www.govinfo.gov/content/pkg/CMR-HE20_9000-00192859/pdf/CMR-HE20_9000-00192859.pdf
- UNOS, “U.S. surpasses 49,000 organ transplants while deceased organ donations dip,” January 28, 2026. It reports 49,064 transplants in 2025 and says that, except for 2020, transplants increased each year since 2013. https://unos.org/media-resources/releases/u-s-surpasses-49000-organ-transplants-while-deceased-organ-donations-dip/
- The congressional report’s footnote points to the OPTN/UNOS release of January 11, 2022, “All-time records again set in 2021.” https://optn.transplant.hrsa.gov/news/all-time-records-again-set-in-2021-for-organ-transplants-organ-donation-from-deceased-donors/

The chart’s own caption remains the project citation: OPTN national data reports, 1988–2025, HRSA.

## Public academic materials

Reviewed and left in place:

- `README.md` identifies the piece as the MSDS 455 final show.
- `app/final_show.html` title remains “Life Flow Final Show.” The fallback text is unchanged.
- `SOURCES_AND_LIMITATIONS.txt`, `scene_disclosures.js`, and `scene_references.js` still carry sources, audit notes, and the generative-AI note.
- `assignments/` remains the coursework record. The show reuses those iterations.

No coursework file was retitled or removed. Whether the public piece should keep the MSDS 455 title, and how visible that origin should be, stays open. The labs homepage was not part of this repair.

## Remaining concerns

- “Noticeable decrease” is the author’s description of the 1.7 percent drop. The year was corrected. The adjective was left as written.
- A partial 2026 row (12,281) is in the CSV and is already excluded by `year <= 2025`.
- This branch is not merged and not deployed.
