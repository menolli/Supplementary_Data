# Supplementary aggregate survey data

**Associated manuscript:** Model-Based Engineering Artifacts as Mechanisms for Organizational Learning: Evidence from an Industry Survey (André Menolli and Edson Oliveira Jr.).

**Related publication:** [Impact and Insights of MBE Adoption in Knowledge Capture and Organization: A Survey of Brazilian Software Companies](https://doi.org/10.5753/jserd.2025.5757).

## Scope and provenance

This deposit candidate reorganizes the retained English-language aggregate workbook supplied by the authors. The study concerns model-based engineering practices in Brazilian software companies. It contains **aggregate tabulations only**, not anonymized participant-level records. The survey platform and original individual responses are not currently accessible to the authors; these aggregates cannot independently establish the original observations, reconstruct individual answers, or support participant-level inference or multivariate reanalysis. Counts and stored proportions were copied without adjustment, imputation, rescaling or simulated responses. The manuscript describes 62 complete questionnaires; this is not an independent verification of the underlying aggregate counts. Differences in displayed percentages may reflect rounding, but the original data and provenance of differing bases cannot be checked.

## Files

- `JCUS_Aggregate_Survey_Data.xlsx`: overview, data dictionary and 13 survey-item worksheets. The revised manuscript question numbers are identified alongside survey section IDs.
- `data/`: 13 UTF-8, comma-delimited CSV tables, one per available survey item. Proportions are fractional values (e.g. 0.60 = 60%). Empty cells mean unavailable or not applicable; recorded zero is preserved.
- `QUESTION_INDEX.csv`: crosswalk of the original survey section, manuscript question, source sheet and relevant article figure/table.
- `DATA_DICTIONARY.csv`: column definitions by file.
- `source/Data_English.xlsx`: byte-identical retained aggregate source, for traceability; it is not raw data.
- `SOURCE_NOTES.md`: analytical mapping, known limitations and preservation notes.

## How to use

Start with the question index. Each CSV and question worksheet has the same table. Multiple-response question rows are selections rather than mutually exclusive respondent groups; do not sum them as a number of persons. Use the source-cell addresses to trace counts and proportions, and the index to identify original worksheet names. For Q2.1 and Q3.1 the original sheet is also listed per row. For transformation matrices, verify labels and record types before using rows in calculations. Stored grouped support proportions were verified against the available rating counts; other reported proportions remain as originally stored.

Only items represented in the available workbook are included. This is not the full questionnaire, and does not supply participant-level data, demographics/context from previous sources, or the detailed textual-transformation (M2T) matrix. No MCA data are reconstructed.

## Deposit and citation

Resource type: Dataset. Suggested version: 1.0.0 (reorganized aggregate material). Deposit DOI to be assigned by the repository; use the DOI for the specific deposited version when citing it. Verify author details, the license and permissions, provenance, and any journal anonymity requirements before public release. No license is asserted in this candidate.

