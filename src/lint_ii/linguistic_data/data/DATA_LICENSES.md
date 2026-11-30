# LiNT-II: licences of bundled data

LiNT-II **code** is licensed under the EUPL-1.2. The **linguistic data files** in this folder are not covered by the EUPL; each is distributed under its own licence:

| Data | Files | Source | Licence |
| --- | --- | --- | --- |
| Word frequencies | `subtlex_wordfreq.parquet` | SUBTLEX-NL | CC BY-NC-SA 4.0 (non-commercial) |
| Noun list (semantic types, compounds) | `nouns_sem_types_*.parquet` | LiNT-II authors; Open Dutch WordNet; OpenTaal; Wiktionary | CC BY-SA 4.0 |
| Other data | `manner_adverbs_*.parquet`, `measurement_units.parquet`, `subtlex_wordfreq_skiplist.parquet` | LiNT-II authors | EUPL-1.2 |

> **Commercial use.** The word frequencies (SUBTLEX-NL) are licensed for non-commercial use only. The LiNT-II score depends on them, and the formula's coefficients were fitted on this file, so **LiNT-II cannot be used for commercial purposes without permission from the SUBTLEX-NL authors.**

### SUBTLEX-NL

The word frequencies are derived from SUBTLEX-NL (Keuleers, Brysbaert & New, 2010), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). These files are distributed under the same licence. Commercial use requires permission from the SUBTLEX-NL authors (Marc Brysbaert, Ghent University).

> Keuleers, E., Brysbaert, M., & New, B. (2010). SUBTLEX-NL: A new measure for Dutch word frequency based on film subtitles. *Behavior Research Methods, 42*(3), 643–650. https://doi.org/10.3758/BRM.42.3.643

### Noun list

The noun list contains 85,924 singular and 78,370 plural Dutch nouns with their semantic type and compound analysis (head and modifier). It is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Sources:

- **Open Dutch WordNet** (ODWN; Postma et al., 2016), licensed under CC BY-SA 4.0: nouns and semantic types. ODWN content was selected and converted to the LiNT-II format.
- **OpenTaal word list** (Stichting OpenTaal, version 2.20.23), licensed under the Revised BSD License and/or CC BY 3.0, used here under CC BY 3.0: confirmation of nouns and their spelling. See [`LICENSE_OpenTaal.txt`](LICENSE_OpenTaal.txt).
- **Wiktionary** (English edition, Dutch nouns; © Wiktionary contributors; extracted with wiktextract (Ylonen, 2022), kaikki.org dump of 1 October 2026), licensed under CC BY-SA 4.0 and GFDL, used here under CC BY-SA 4.0: confirmation of nouns, and word senses used as evidence for annotation.
- **LiNT-II authors**: all other nouns and semantic types, and the compound analysis, released under CC BY-SA 4.0.

Because ODWN and Wiktionary are licensed share-alike, the noun list is distributed under CC BY-SA 4.0. The source of each noun and of its semantic type is recorded per entry in the columns `noun_source` and `type_source`.

Earlier versions of the noun list (LiNT-II 0.1.5 and before) were partly based on the Referentiebestand Nederlands (RBN), distributed by the Instituut voor de Nederlandse Taal (INT) under a non-commercial licence; those releases keep their original terms. For the current version, RBN (version 2.0.1) was used only to identify which entries depended on RBN; these entries were re-sourced from the open resources above, re-annotated by the LiNT-II authors, or removed.

> Postma, M., van Miltenburg, E., Segers, R., Schoen, A., & Vossen, P. (2016). Open Dutch WordNet. In *Proceedings of the Eighth Global WordNet Conference (GWC 2016)*, 302–310.

> Stichting OpenTaal. Nederlandse woordenlijst, version 2.20.23. https://github.com/OpenTaal/opentaal-wordlist

> Ylonen, T. (2022). Wiktextract: Wiktionary as machine-readable structured data. In *Proceedings of the Thirteenth Language Resources and Evaluation Conference (LREC 2022)*, 1317–1325.
