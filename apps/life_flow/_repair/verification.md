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

## Independent OPTN check

HHS Report to Congress, *2020–2021 Scientific and Clinical Status of Organ Transplantation*, Table 1, “Based on OPTN data available as of December 31, 2022”:

- 2019: 39,719
- 2020: 39,036
- 2021: 41,354

The report states that transplants decreased by 1.7 percent in 2020 from 2019, then increased by about 5.9 percent in 2021.

UNOS, 28 January 2026, “U.S. surpasses 49,000 organ transplants”: 49,064 organ transplants in 2025. The same release says that, with the exception of 2020, transplants have increased each year since 2013, and that kidney transplants in 2025 were 27,573. The show file has 27,574 kidney transplants in 2025.

The subtitle now says 2020. The chart annotation was already 2020. The plotted file was not rewritten.

## Public academic materials

Reviewed and left in place:

- `README.md` identifies the piece as the MSDS 455 final show.
- `app/final_show.html` title remains “Life Flow Final Show.” The fallback text is unchanged.
- `SOURCES_AND_LIMITATIONS.txt`, `scene_disclosures.js`, and `scene_references.js` still carry sources, audit notes, and the generative-AI note.
- `assignments/` remains the coursework record. The show reuses those iterations.

No coursework file was retitled or removed. How visible the course label should be on the labs homepage is a later publication choice. That homepage was not part of this repair.

## Remaining concerns

- The show file’s 2021 total is 41,356. The congressional table, from OPTN data as of the end of 2022, says 41,354. The 2025 total is 49,065 in the file and 49,064 in the January 2026 UNOS release. OPTN totals move when records are corrected. The plotted series was left as published in this project.
- “Noticeable decrease” is the author’s description of the 1.7 percent drop. The year was corrected. The adjective was left as written.
- A partial 2026 row (12,281) is in the CSV and is already excluded by `year <= 2025`.
- This branch is not merged and not deployed.
