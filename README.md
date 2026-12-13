# pharma-history

*Source code is kept private and is available on request.*

## Old pharmacopoeias, read as data

When a remedy was dropped from the British Pharmacopoeia, did it disappear everywhere? This project lines up editions, lists the remedies that were removed, maps them to modern plant species and checks whether those species are still official medicines in other living traditions.

**The answer is no.** Of 521 removals between 1864 and 1993, 199 were resolved to a species, and **95 of them (48%) are still official elsewhere**, against 21% for a random control.

<p align="center"><img src="figures/survival_vs_control.png" width="80%" alt="Survival vs control"></p>

## The method in four steps

**1 · Collect.** A night pipeline of eight stages (`stage0_search.py` to `stage7_report.py`) searches the Internet Archive for digitised pharmacopoeias, dispensatories and formularies, downloads them with a manifest, grades every text as GOOD, NOISY or BROKEN OCR, extracts monograph headings, builds a timeline, cross-checks, extracts procedures and writes a report. Headings are matched on an OCR-aware letter skeleton plus Levenshtein distance.

**2 · Bridge old names to species.** Seven language models act as scouts. Every prompt starts with the same header, and all models answer in one nine-column table with four record types: S (source), V (substance), F (fact about a source) and C (name bridge). A script merges the tables of seven models into one. A section closes when novelty stays under 5% for two rounds. One lesson: six models' direct answers gave 63 records, while one index (the RCP 1896 nomenclature) gave 632 name bridges.

**3 · Count survival.** A species counts as alive only in a monograph context. A random control of 150 species (seed 20260819) runs through the same sieve. Each survivor is checked for independent evidence: a non-Indian compendium or its own Sanskrit tradition.

**4 · Check the literature.** Searches use synonyms and exact-phrase quotes; quotes alone change one reference count from 31 to 13 papers, so seven reference queries with known answers run before every batch.

## What the numbers say

| Result | Value |
|---|---|
| Removals from the British Pharmacopoeia, 1864 to 1993 | 521 |
| Resolved to a binomial and checked | 199 |
| Alive today in a monograph context | **95 / 199 = 48%** |
| Random control | 32 / 150 = 21% |
| Survivors not explained by colonial inheritance | 92 / 95 (97%) |
| United States: alive / checked | 30 / 73 = 41% |
| 1932 omissions found again in the 1934 Codex | 260 / 363 |
| Binomials extracted from historical scans | 1,743 unique (1,857 after GBIF cleaning) |
| Unattended run | 1,435 candidate texts, 291 downloaded, 244 good OCR, 74,991 headings |

<p align="center"><img src="figures/survival_by_edition.png" width="85%" alt="Survival by edition"></p>

Three labelings of raw-material origin show colonial material removed about 2.4 to 2.9 times as often as local material (48% vs 20%, 46% vs 16%, 50% vs 20%). The edition diff of 1864, 1885 and 1914 (641, 815 and 760 monographs) found 285 entries dropped from 1864 to 1885, 435 dropped from 1885 to 1914, and 73 that vanished in 1885 and returned in 1914. Removed entries often moved to another compendium rather than disappearing.

## The lead

Of six candidates checked against mass screenings, one clean lead remains: ***Siphonodon celastrineus* seeds, for fever.** All 16 papers found concern triterpenes from the bark; the historical use was the seeds.

## Sources

The list of 521 removals is taken from Miflin (1994). Historical sources come from the Internet Archive and other digital libraries, with rights per item. The alchemical-dictionaries reference dataset is CC BY 4.0 by its authors.

> Copyright © 2026 Serghei Brinza. All rights reserved.
