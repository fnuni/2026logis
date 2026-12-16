# Data for: A Critical Review of Decision Models for Specimen Transport and Laboratory Intake in Healthcare Logistics

Version 1.2.0 of the supplementary data and reproduction code. The [Zenodo concept DOI](https://doi.org/10.5281/zenodo.25083665) links all versions.

[Download the archive](deposito-zenodo.zip) and extract the `deposito-zenodo-1.2.0` folder before running the commands below.

## Reproduce the results

From this folder, with Python 3.9 or later and no other package:

```sh
python3 code/riproduci.py
```

The script recomputes from the files below the agreement per field and overall, the counts of model elements, the evidence profile of the primary studies, the retrieval of the 32 studies by the logged search, the counts of the targeted, extended and laboratory checks and the DD/EO counts, writes them to `reproduced/` and prints PASS or FAIL for each check.

## Files

| File | Content |
|---|---|
| corpus-32-adjudicated.csv | 32 direct studies (D01-D32) with the adjudicated values of the 21 codebook fields and the text version read |
| codebook.csv | Fields, allowed values and coding instructions |
| coding-reader-A.csv | Independent full-text coding by reader A (672 rows; D24 coded by a reader outside the authors' institutions) |
| coding-reader-B.csv | Independent full-text coding by reader B (672 rows) |
| agreement-per-field.csv | Agreement and Cohen's kappa per field before discussion. A blank kappa denotes the single-category case. The total row also preserves the pooled calculation for traceability. |
| reconciliation-log.csv | The 44 disagreements, outcome of discussion and adjudication |
| search-strings.csv | Historical Scopus and Web of Science strings |
| scopus-run-log.csv | Execution of Scopus blocks 1 and 2 on 11 December 2026: string, time, records displayed, rows exported, export file |
| scopus-identifiers-block1.csv, scopus-identifiers-block2.csv | EID, DOI, title, year and source of every exported Scopus record (876 and 1,956) |
| scopus-coverage-by-study.csv, scopus-coverage-summary.csv | Which direct studies each Scopus block retrieves |
| logged-search/ | Extension of 15 December 2026: queries for PubMed and OpenAlex, run log with UTC times, identifiers of all returned records, checksums of the stored responses, keyword filters, and the logged queries that retrieve each of the 32 studies |
| extended-check-judgments.csv | The 108 records outside the update register that match the keyword filter, with eligibility, category, reason and basis (title and abstract) |
| laboratory-model-judgments.csv, laboratory-models.csv | The 35 records that match the laboratory-model filter, with the reason for retaining or excluding each, and the description of the eight laboratory models |
| lorenz-*.csv | Overlap with the 90 publications classified by Lorenz et al. (2026); the crosswalk covers the authors' original inventory of 110 records, of which the 32 direct studies are a subset |
| update/ | Database and citation-source log, queries, deduplicated record identifiers, independent screening decisions and blind recheck; three flags record keyword hits on title plus abstract, with the case-insensitive patterns in targeted-filter.json |
| targeted-judgments.csv | All 52 keyword matches, original publication language and venue, eligibility, initial and current judgments, sources and locators. The targeted synthesis uses 47 eligible English-language journal records. An operational route plus a decision on specimen-to-run assignment or run start qualifies. |
| commitment-indicators.csv | DD and EO flags for readers A and B, reason and source locators. DD requires an owner, a decision time and binding consequences; EO requires expiry without confirmation and release of capacity. |
| model-comparison.csv, sensitivity-cases.csv | Source and locator information for the comparison matrix and original sensitivity coding |
| illustrative-results.csv, code/esempio_illustrativo.py | Synthetic experiment results and NumPy simulation. From the package root, run `python3 code/esempio_illustrativo.py --csv reproduced/illustrative-results.csv` to recreate the summary. |
| full-day-sensitivity-results.csv, code/analisi_sensibilita.py | Full-day analysis (Python 3.10, NumPy 2.2.6). Run `python3 code/analisi_sensibilita.py --csv reproduced/full-day-sensitivity-results.csv` to recreate it. `--check` compares the two simulators and tests arrivals at and after the final run. The CSV includes overflow counts and paired 95% Monte Carlo intervals for updated-forecast offers versus no reservation. |
| code/riproduci.py | Reproduction script (standard library only) |
| code/authors-workflow/ | Scripts used in the authors' working folder to build the manuscript tables from the original Excel sheets; not needed for reproduction |

Rationales and locators are in Italian, as written by the readers. D18 was not coded (only the first page was accessible). Full texts, abstracts and original screening workbooks are excluded.

## Changes for the revised manuscript

- The targeted check evaluated 46 eligible full texts and identified Wolfinger et al. as a joint routing and run-assignment model. The supplementary title-and-abstract check uses its own denominator. The 4,471 records are the logged retrieval set.
- The two supplementary judgment files are built directly from the working CSVs. The basis column records the evidence available for each judgment.
- The full-day simulation counts urgent arrivals beyond the final run as overflow. It reports paired Monte Carlo intervals and the number of unassigned urgent specimens in each setting. The two-batch example is also supplied.
- The agreement table reports an undefined kappa for focal_result, where both readers used the same single category.
