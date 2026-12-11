# Data for: Does a Feasible Route Guarantee a Feasible Laboratory Batch? A Critical Review of Decision Models for Specimen Transport and Laboratory Intake

Version 1.0.1. Cite all versions with DOI 10.5281/zenodo.25083665.

[Download the data and scripts](deposito-zenodo.zip) and extract the archive before running the commands below.

## Reproduce the results

From the extracted `deposito-zenodo` folder, with Python 3.9 or later and no other package:

```sh
python3 code/riproduci.py
```

The script recomputes from the files below the agreement per field and overall, the counts of model elements, the evidence profile of the primary studies and the Scopus coverage, writes them to `reproduced/` and prints PASS or FAIL for each check.

## Files

| File | Content |
|---|---|
| corpus-32-adjudicated.csv | 32 direct studies (D01-D32) with the adjudicated values of the 21 codebook fields and the text version read |
| codebook.csv | Fields, allowed values and coding instructions |
| coding-reader-A.csv | Independent full-text coding by reader A (672 rows; D24 coded by a reader outside the authors' institutions) |
| coding-reader-B.csv | Independent full-text coding by reader B (672 rows) |
| agreement-per-field.csv | Agreement and Cohen's kappa per field before discussion; the total pools all 651 field pairs |
| reconciliation-log.csv | The 44 disagreements, outcome of discussion and adjudication |
| search-strings.csv | Historical Scopus and Web of Science strings |
| scopus-run-log.csv | Execution of Scopus blocks 1 and 2 on 11 December 2026: string, time, records displayed, rows exported, export file |
| scopus-identifiers-block1.csv, scopus-identifiers-block2.csv | EID, DOI, title, year and source of every exported Scopus record (876 and 1,956) |
| scopus-coverage-by-study.csv, scopus-coverage-summary.csv | Which direct studies each Scopus block retrieves |
| lorenz-*.csv | Overlap with the 90 publications classified by Lorenz et al. (2026); the crosswalk covers the authors' original inventory of 110 records, of which the 32 direct studies are a subset |
| code/riproduci.py | Reproduction script (standard library only) |
| code/authors-workflow/ | Scripts used in the authors' working folder to build the manuscript tables from the original Excel sheets; not needed for reproduction |

Rationales and locators are in Italian, as written by the readers. D18 was not coded (only the first page was accessible). Full texts and Scopus abstracts are not redistributed.

## Changes from version 1.0.0

- Scopus run log completed with the number of records displayed, equal to the rows exported, and the note that a first export stopped at 10 records was repeated.
- Identifiers of the exported Scopus records added.
- Reproduction script added; the working scripts moved to code/authors-workflow/.
