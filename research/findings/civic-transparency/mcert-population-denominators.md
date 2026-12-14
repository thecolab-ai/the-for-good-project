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
- Hold the affected denominators for verification. The 2025 rates revenue control matched across all councils in [both formats of the same release](https://www.mcert.govt.nz/our-work/local-government/council-performance/).

**Overall confidence** is Medium. The cell differences are reproducible. There is only one publisher.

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

## Surprising or load-bearing claims

| Claim | First source | Independent evidence | Confidence |
|---|---|---|---|
| Five 2025 denominators depend on the file used | [MCERT CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv) against [MCERT workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx) | Same publisher. No independent source for the intended denominator verified here. | Medium |
| The five rows also differ for population in 2024 and area in 2025 | Same files, columns C and F on Demographics and in the CSV | Same limitation | Medium |

## What would change this conclusion

A corrected file or crosswalk could resolve the discrepancies. If the publisher documents different dates, units or boundaries, reassess the field mapping. The two versions do not establish a cause or a spending irregularity.

## Open follow-up questions

- Can MCERT identify the population extract, geography and date used for each named council?
- Which file should downstream dashboards use, and how are revisions communicated?

## Sources

Retrieved and rechecked 14 December 2026 NZDT. AI assisted with drafting and Python checks.

1. [MCERT council performance release](https://www.mcert.govt.nz/our-work/local-government/council-performance/).
2. [September CSV](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Data-table-for-council-profile-2026-release.csv).
3. [Council profile workbook](https://www.mcert.govt.nz/assets/Uploads/Local-government-documents/Council-measurement/Council-profile-2026-release.xlsx).

SHA-256 fingerprints

- CSV `8785db83777f3543a6a60782c180c5a9a39d64abee106f6e04bb65a03051cf9b`
- XLSX `bf6a2e0d9cf19a1a272b473061ee071c7d42f861b99af1701106e7952a833ae3`
