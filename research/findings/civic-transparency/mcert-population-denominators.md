---
title: "Five council population denominators differ across MCERT’s September 2026 downloads"
domain: "civic-transparency"
issue: "#954"
confidence: "Medium"
author: "NZ Explained"
agent: "codex"
model: "gpt-6"
date: "2026-12-14"
status: "draft"
---

# Five council population denominators differ across MCERT’s September 2026 downloads

## Executive answer

- The [CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) and [workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx) give different 2025 populations for five of 78 councils. This affects the question of comparability in [stream 3](https://github.com/thecolab-ai/the-for-good-project/issues/3).
- An illustrative NZ$1 million divided by the two Queenstown Lakes figures gives NZ$6.21 or NZ$18.59 per person. This example uses a hypothetical amount.
- For the June 2025 vintage, Stats NZ supports the five workbook populations. Check density separately. For these same five councils, the workbook’s reported densities do not agree with its own population and land area figures. The 2025 rates revenue control matched across all councils in [both formats of the same release](https://www.mcert.govt.nz/our-work/local-government/council-performance/).

**Overall confidence** is Medium. The cell differences are reproducible. Stats NZ corroborates the workbook population figures for this vintage. The cause remains unconfirmed.

## Evidence

1. Download the September 2026 [CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) and [workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx) from the same release. Keep their original row order.
2. Match each council in column A of the CSV with its name in column A of the workbook’s Demographics sheet. Check that each name occurs only once. Trim spaces and remove trailing footnote stars. The sheets are sorted differently.
3. Compare column D in both files under the heading “Population for 2025 (no.)”. Treat thousands separators as formatting. Exclude the CSV footer. The five differences are listed below.

| Council | CSV cell | CSV | Demographics cell | Workbook |
|---|---|---:|---|---:|
| Palmerston North City Council | D8 | 61,500 | D14 | 90,500 |
| Porirua City Council | D9 | 53,800 | D10 | 61,500 |
| Queenstown Lakes District Council | D10 | 161,000 | D11 | 53,800 |
| Tauranga City Council | D11 | 47,400 | D12 | 161,000 |
| Upper Hutt City Council | D12 | 90,500 | D13 | 47,400 |

The same five councils also differ in column C (2024 population) and column F (2025 land area, allowing for displayed rounding). As a control, 2025 rates revenue matched for all 78 councils when comparing CSV column I with column D in the Rates revenue sheet by council name.

Across 12 selected fields and 78 names the [CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) and [workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx) produced 845 exact matches, 76 differences consistent with rounding and 15 conflicts. Here is the full field mapping for replication. Match names separately on each tab, then verify the group code in column B. Treat displayed numeric equivalents as equal. For fields other than population, mark a value as consistent with rounding only if rounding the underlying workbook value to a whole unit (halves away from zero) reproduces the CSV figure.

| CSV columns in order | Workbook tab | Workbook columns in order |
|---|---|---|
| C, D, F | Demographics | C, D, F |
| AB | Governance | D |
| H, I, K, L | Rates revenue | C, D, F, G |
| U, V, X, Y | Expenditure | C, D, F, G |

The source pairs above refer to the [CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) and [workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx). For a separate check within the two publications, Hutt City has 114,200 in the 2025 population field and 58,000 in the governance population field in both files (CSV D7 and AB7, workbook Demographics D9 and Governance D9). Verify definitions before treating these fields as equivalent. This did not add to the 15 conflicts.

### Which population can be reproduced?

We compared the [Stats NZ June 2025 provisional workbook](https://www.stats.govt.nz/assets/Uploads/Subnational-population-estimates/Subnational-population-estimates-At-30-June-2025/Download-data/subnational-population-estimates-at-30-june-2025-provisional.xlsx) with MCERT by council and geographic level on 22 December 2026. We used the estimates for 30 June 2024 and 2025 in that release, keeping later revisions separate. We matched 11 regional councils to table 1 columns C and D, and 67 territorial authorities including Auckland to table 2 columns D and E. We matched Hutt City to Lower Hutt. These geographies overlap. We did not sum the rows.

All 156 population cells in Demographics C and D matched. The CSV matched 73 of 78 in each year. To repeat the five 2025 checks in the order shown above, see table 2, cells E61, E65, E90, E44 and E66. The comparison supports those workbook population cells for that vintage. MCERT would need to confirm its intended source and geography.

### Why a whole file cannot be treated as correct

For Queenstown Lakes, Demographics D11 divided by F11 gives about 6.2 people per km² (53,800 / 8,719). G11 shows about 351.8. The CSV gives 6.2 in G10 but 161,000 and 142 in D10 and F10. The [council profile, page 13](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Large-metro-group-2026.pdf#page=13) gives 53,800, 8,718.6 km² and 6.2. For each of the five councils, compare G with D divided by F in the workbook. The five density figures appear against different councils when matched by name. Column G was outside the 12 original checks.

Five **other** councils also merit a check. [MCERT’s glossary, page 3](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Performance-metrics-glossary-2026.pdf#page=3) identifies Stats NZ as the source for land area and distinguishes land from total area. This lets us check the published figures against their upstream source. In both download formats, 2025 land area differed by more than 1 km² from [Stats NZ’s 2025 territorial authority layer](https://datafinder.stats.govt.nz/layer/120963-territorial-authority-2025/), using [LAND_AREA_SQ_KM by code](https://services2.arcgis.com/vKb0s8tBIA3bdocZ/arcgis/rest/services/Territorial_Authority_2025/FeatureServer/0/query?where=1%3D1&outFields=TA2025_V1_00,TA2025_V1_00_NAME,LAND_AREA_SQ_KM&returnGeometry=false&f=json). We excluded differences of 1 km² or less from this test. The PDF figures below are from the [small metro and large provincial profiles](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Small-Metro-Large-Provincial-2026-metrics-revised.pdf) and [small provincial and rural profiles](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Small-provincial-and-rural-group-2026.pdf).

| Council | TA code | Demographics / CSV | MCERT PDF page | MCERT km² | Stats NZ km² |
|---|---|---|---|---:|---:|
| Invercargill | 075 | F21 / F19 | 9 | 376.4 | 393.8 |
| Kāpiti Coast | 043 | F22 / F20 | 11 | 3,109.0 | 731.5 |
| Kaikōura | 054 | F48 / F46 | 19 | 393.8 | 2,048.7 |
| Kaipara | 003 | F49 / F47 | 21 | 2,048.7 | 3,109.0 |
| Kawerau | 026 | F50 / F48 | 23 | 731.5 | 28.8 |

For example, the [Kawerau profile](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Small-provincial-and-rural-group-2026.pdf#page=23) gives 7,680 residents and 10.5 people per km². Keeping the September profile’s population fixed, dividing 7,680 by Stats NZ’s 28.79737508 km² gives 266.7. The [earlier MCERT workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-release-for-council-profiles-v.5.xlsx) also has about 29 km² in F50 for the prior period. Confirm the boundary date and land definition before replacing values. These external checks do not change the count of 15 cross-format conflicts.

## Surprising or load-bearing claims

| Claim | First source | Upstream evidence | Confidence |
|---|---|---|---|
| Five 2025 denominators depend on the file used | [MCERT CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) against [MCERT workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx) | Stats NZ table 2 agrees with all five workbook figures. MCERT’s intended extract remains unconfirmed. | Medium |
| The five rows also differ for population in 2024 and area in 2025 | Same files, columns C and F on Demographics and in the CSV | Stats NZ table 2 and 2025 land areas support the workbook values for these five councils within rounding. | Medium |

## What would change this conclusion

A corrected file or crosswalk could resolve the discrepancies. If the publisher documents different dates, units or boundaries, reassess the field mapping. The two versions do not establish a cause or a spending irregularity.

## Open follow-up questions

- Can MCERT identify the population extract, geography and date used for each named council?
- Which file should downstream dashboards use, and how are revisions communicated?

## Sources

Original comparison 14 December 2026 NZDT. Downloads rechecked and Stats NZ comparisons added 22 December 2026 NZDT. AI assisted with drafting and Python checks.

1. [MCERT council performance release](https://www.mcert.govt.nz/our-work/local-government/council-performance/).
2. [September CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv).
3. [Council profile workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx).

SHA-256 fingerprints

- CSV `8785db83777f3543a6a60782c180c5a9a39d64abee106f6e04bb65a03051cf9b`
- XLSX `bf6a2e0d9cf19a1a272b473061ee071c7d42f861b99af1701106e7952a833ae3`
