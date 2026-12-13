# pharma-history

A history-of-pharmacy corpus and a set of Python batch scripts that treat old pharmacopoeias as data. The project lines up editions, lists the remedies that were removed, maps them to modern plant species and checks whether those species are still official medicines in other traditions today. Main result: of 521 remedies removed from the British Pharmacopoeia between 1864 and 1993, 199 were resolved to a species, and 95 of those (48%) still appear in a monograph context in other living compendia, against 21% for a random control of 150 species. The project found no new medicine. It ends with a counting method, one measured pattern and one testable lead.

## In short

- 521 removals from the British Pharmacopoeia (1864 to 1993), taken from Miflin (1994); 95 of 199 resolved species (48%) still official elsewhere, against 32 of 150 (21%) in a random control with a fixed seed.
- 92 of 95 survivors (97%) are not explained by colonial inheritance: 65 survive in non-Indian compendia and 27 have their own Sanskrit tradition.
- A first unattended run found 1,435 candidate texts on the Internet Archive, downloaded 291, graded 244 of them as good OCR and extracted 74,991 monograph headings.
- Of 363 omissions in the 1932 British Pharmacopoeia, 260 reappear in the 1934 British Pharmaceutical Codex: removed entries often moved to another compendium rather than disappearing.

<p align="center"><img src="figures/survival.png" width="85%" alt="Share of removed remedies still official elsewhere, against a random control, and by edition of removal."></p>
<p align="center"><em>Share of removed remedies still official elsewhere, against a random control, and by edition of removal.</em></p>

## What it does

- Searches the Internet Archive for digitised pharmacopoeias, dispensatories and formularies with full text, and downloads them with a manifest and a pending queue.
- Grades every downloaded text as GOOD, NOISY or BROKEN OCR before use.
- Extracts monograph headings from each edition and diffs consecutive editions.
- Cross-checks each removal candidate against all other collected editions, to separate national removals from removals everywhere.
- Maps old apothecary names to modern binomials (checked in GBIF) and looks for each species in modern pharmacopoeias and herbal monograph collections.
- Tests the survival figure against a random control and a colonial-echo check, then checks the remaining candidates against mass screenings and the literature.

## Method

**Night pipeline.** Eight stages (`stage0_search.py` to `stage7_report.py`): search, download, OCR quality, monograph extraction, timeline, cross-check, procedure extraction and report. Headings are matched on an OCR-aware letter skeleton plus Levenshtein distance.

**Multi-model protocol.** Seven language models act as scouts. Every prompt starts with the same fixed header, and all models answer in one nine-column tab-separated table with four record types: S (source), V (substance), F (fact about a source) and C (name bridge). A script merges the tables of seven models into one. A section closes when fewer than 5% of new verified records are novel for two rounds in a row. A lesson recorded in the project: six models' direct answers gave 63 records, while one index (the RCP 1896 nomenclature) gave 632 name bridges.

**Survival count.** A species counts as alive only when it appears in a monograph context, which lowers the count by 11%. A random control of 150 species (seed 20260819) is run through the same sieve. Each survivor is checked for independent evidence, either a non-Indian compendium or its own Sanskrit tradition.

**Literature gap check.** Searches use synonyms and exact-phrase quotes. Quotes alone change one reference count from 31 to 13 papers, so seven reference queries with known answers run before every batch.

## Results

| result | value |
|---|---|
| Removals from the British Pharmacopoeia, 1864 to 1993 | 521 |
| Removals resolved to a binomial and checked | 199 |
| Alive today under a strict monograph context | 95 / 199 = 48% |
| Random control through the same sieve | 32 / 150 = 21% |
| Survivors not explained by a colonial echo | 92 / 95 (97%) |
| United States: species checked / alive | 73 / 30 = 41% |
| 1932 omissions found in the 1934 Codex | 260 / 363 |
| Removal candidates (1864, 1885, 1914 diff) checked against 289 editions | 11 removed everywhere, 49 alive elsewhere, 3 only in British editions (of 63) |
| Binomials extracted from historical scans | 1,743 unique (1,857 after GBIF cleaning) |
| Clean testable lead | 1: *Siphonodon celastrineus* seeds, for fever |

Survival share by edition of removal:

| edition | alive / removed | share |
|---|---|---|
| 1885 | 3 / 8 | 38% |
| 1914 | 20 / 40 | 50% |
| 1932 | 49 / 96 | 51% |
| 1948 | 8 / 18 | 44% |

Three labelings of raw-material origin show colonial material removed about 2.4 to 2.9 times as often as local material (48% vs 20%, 46% vs 16%, 50% vs 20%).

The edition diff of 1864, 1885 and 1914 (641, 815 and 760 monographs) found 285 entries dropped from 1864 to 1885, 435 dropped from 1885 to 1914, and 73 that vanished in 1885 and returned in 1914.

Of six candidates checked against mass screenings, three were excluded. For the one clean lead, all 16 papers found concern triterpenes from the bark, while the historical use was the seeds, for fever.

The project's own conclusion: no medicine was found; the result is a way to count, one observation and one testable candidate. It does not show that the forgotten remedies work.

## Status and limitations

- Status: paused. The planned ranked list of 50 to 150 candidates was not reached.
- Older project files give different figures for two results (USA 70/29 instead of 73/30; 1885 share 50% instead of 38%).
- Two objections stay open: survival may reflect cheapness rather than efficacy, and a zero in the literature may mean a false historical indication. Counting cannot resolve either.
- Literature counts come from Europe PMC. In one scan run, 936 of 1,651 apparent zero counts were OCR-broken names.
- Not done: archive requests for screening data on the six candidate species; several national pharmacopoeias and online databases could not be fetched.
- Only 6 of the 1932 rename pairs could be extracted reliably; the rest needs manual pairing from the scan.
- No automated tests, no requirements file and no single driver script. Many scripts still point to an older corpus path.

## Licence

The list of 521 removals is taken from Miflin (1994), a third-party dissertation; its licence is unclear. The historical sources come from the Internet Archive and other digital libraries; rights are per item and are not recorded in the project. Modern compendia used for the survival check are not included. The third-party alchemical-dictionaries dataset, used as a reference and not committed, is released under CC BY 4.0 by its authors.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
