# **LiNT-II**: readability assessment for Dutch

[![License: EUPL v1.2](https://img.shields.io/badge/License-EUPL%20v1.2-blue.svg)](LICENSE)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/downloads/)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vanboefer/lint_ii/HEAD?urlpath=%2Fdoc%2Ftree%2Flint_ii_demo.ipynb)

## Table of contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Usage](#usage)
    - [Create `ReadabilityAnalysis` from text](#create-readabilityanalysis-from-text)
    - [Get LiNT-II score and difficulty level](#get-lint-ii-score-and-difficulty-level)
    - [Get linguistic features](#get-linguistic-features)
    - [Get dictionary with detailed analysis](#get-dictionary-with-detailed-analysis)
    - [Visualization in Jupyter Notebook (Binder)](#visualization-in-jupyter-notebook-binder)
4. [What is LiNT-II?](#what-is-lint-ii)
    - [Features used in the formula](#features-used-in-the-formula)
    - [LiNT-II score](#lint-ii-score)
    - [Difficulty levels](#difficulty-levels)
    - [Additional features](#additional-features)
5. [Data and Licensing](#data-and-licensing)
6. [Changelog (releases)](#changelog)
7. [References and Credits](#references-and-credits)

> ⚠️ **Licensing:** LiNT-II code is licensed under EUPL-1.2, but the bundled linguistic data (SUBTLEX-NL, noun list) is **not licensed for commercial use**. See [Data and Licensing](#data-and-licensing).

## Introduction

**LiNT-II** is a readability assessment tool for Dutch. The library:

- calculates a **readability score** for a text using the [LiNT-II formula](#lint-ii-score), and 
- provides an **analysis** per sentence, based on the [4 features that are used in the formula](#features-used-in-the-formula) + a set of [additional features](#additional-features) that are not part of the formula, but could be also relevant for readability.

**LiNT-II** is a new implementation of the original [LiNT tool](#original-lint). The main differences between **LiNT** and **LiNT-II** are:

- The **NLP tools** used to extract linguistic features from the text. LiNT has [T-Scan](https://github.com/CentreForDigitalHumanities/tscan) under the hood, while LiNT-II uses [spaCy](https://spacy.io/).
- The **coefficients** (weights) used in the formula. Since the features are calculated differently, [a new linear regression model was fitted on the original reading comprehension data from LiNT](./regression_data_and_results). This resulted in new coefficients. The performance of the LiNT-II model is the same as the original LiNT: **adjusted R<sup>2</sup> = 0.74**, meaning that the model explains 74% of the variance in the comprehension data.

For detailed information, please refer to [What is LiNT-II?](#what-is-lint-ii) and [LiNT-II documentation](https://vanboefer.github.io/lint_ii/).

## Installation

### Quick install

1. Create an environment with **Python 3.11**<sup>[1]</sup>
2. Run:

```bash
pip install lint_ii
python -m spacy download nl_core_news_lg
```
<sup>[1]</sup> **Python 3.11** will trigger installation of **spaCy 3.7**, which is the recommended version for LiNT-II. For more details about this, see [here](./regression_data_and_results).

### Support for other Python versions

LiNT-II also supports Python 3.12 and 3.13, which install spaCy 3.8. Note that this is not the recommended configuration; for more details, see [here](./regression_data_and_results).

## Usage

### Create `ReadabilityAnalysis` from text

```python
>>> from lint_ii import ReadabilityAnalysis

>>> text = """De Oudegracht is het sfeervolle hart van de stad.
In de middeleeuwen was het hier een drukte van belang met de aan- en afvoer van goederen. 
Nu is het een prachtige plek om te winkelen en te lunchen of te dineren in de oude stadskastelen."""

>>> analysis = ReadabilityAnalysis.from_text(text)
Loading Dutch language model from spaCy... ✓ nl_core_news_lg
```

#### Note:
LiNT-II can process plain text or markdown. Other formats (e.g. html) or very "unclean" text might produce inaccurate results due to sentence segmentation issues.

### Get LiNT-II score and difficulty level

You can see the score and difficulty level for the whole document and/or per sentence:

```python
>>> analysis.lint.score
48.21821023715232

>>> analysis.lint.level
3

>>> analysis.lint_scores_per_sentence
[18.488663741182307, 54.29401862227567, 63.24784032931867]
```

### Get linguistic features

All the linguistic features can be accessed on a text-level, a sentence-level, and a word-level (if applicable). This includes the 4 features used in the formula (e.g. word frequency), as well as additional features related to readability (e.g. passive constructions). For example:

Getting the mean word frequency for the whole text:

```python
>>> analysis.mean_log_word_frequency
4.208347333820788
```

Getting the list of content words in each sentence:
```python
>>> for sent in analysis.sentences:
      print([feat.text for feat in sent.content_words])
['oudegracht', 'sfeervolle', 'hart', 'stad']
['middeleeuwen', 'drukte', 'belang', 'afvoer', 'goederen']
['prachtige', 'plek', 'winkelen', 'lunchen', 'dineren', 'oude', 'stadskastelen']
```

Getting the word frequencies for each content word in the text:
```python
>>> frequencies = {
    feat.text:freq
    for feat in analysis.word_features
    if (freq := feat.word_frequency) is not None
}
print(frequencies)
{'hart': 5.293120582960477, 'stad': 5.435577664689725, 'middeleeuwen': 3.423686536423184, 'drukte': 3.96775458077346, 'belang': 4.509063243912051, 'afvoer': 3.3845344124610364, 'goederen': 3.7985612410265284, 'prachtige': 4.7805033384066125, 'plek': 5.249034299064351, 'winkelen': 4.177454440810221, 'dineren': 3.893254653252401, 'oude': 5.436741798693928, 'stadskastelen': 1.359228547196266}
```

For a list of available properties, refer to the documentation in [`readability_analysis.py`](./src/lint_ii/core/readability_analysis.py), [`sentence_analysis.py`](./src/lint_ii/core/sentence_analysis.py), and [`word_features.py`](./src/lint_ii/core/word_features.py).


### Get dictionary with detailed analysis

For a human-readable dictionary with a detailed analysis, use the `get_detailed_analysis()` method. Note that running this method calculates all 13 features (core + additional), which might be a bit slow. If you need only some of the features, accessing them directly is faster.

```python
>>> detailed_analysis = analysis.get_detailed_analysis()
```

```python
>>> detailed_analysis.keys()
dict_keys(['document_stats', 'sentence_stats', 'contextually_new_words'])
```

```python
>>> detailed_analysis['document_stats']
{'sentence_count': 3,
 'document_lint_score': 48.21821023715232,
 'document_difficulty_level': 3,
 'min_lint_score': 18.488663741182307,
 'max_lint_score': 63.24784032931867}
 ```

 ```python
>>> detailed_analysis['sentence_stats'][0]
{'text': 'De Oudegracht is het sfeervolle hart van de stad.',
 'score': 18.488663741182307,
 'level': 1,
 'mean_log_word_frequency': 5.364349123825101,
 'top_n_least_freq_words': [('hart', 5.293120582960477),
  ('stad', 5.435577664689725)],
 'proportion_concrete_nouns': 0.5,
 'concrete_nouns': ['stad'],
 'abstract_nouns': [],
 'undefined_nouns': ['hart'],
 'unknown_nouns': ['oudegracht'],
 'max_sdl': 3,
 'sdls': [{'token': 'de', 'dep_length': 0, 'heads': ['Oudegracht']},
  {'token': 'oudegracht', 'dep_length': 3, 'heads': ['hart']},
  {'token': 'is', 'dep_length': 2, 'heads': ['hart']},
  {'token': 'het', 'dep_length': 1, 'heads': ['hart']},
  {'token': 'sfeervolle', 'dep_length': 0, 'heads': ['hart']},
  {'token': 'hart', 'dep_length': 0, 'heads': ['hart']},
  {'token': 'van', 'dep_length': 1, 'heads': ['stad']},
  {'token': 'de', 'dep_length': 0, 'heads': ['stad']},
  {'token': 'stad', 'dep_length': 2, 'heads': ['hart']}],
 'content_words_per_clause': 4.0,
 'content_words': ['oudegracht', 'sfeervolle', 'hart', 'stad'],
 'finite_verbs': ['is'],
 'sent_length': 9,
 'mean_clause_length': 9.0,
 'passives': [],
 'n_subordinate_clauses': 0,
 'subordinate_clauses': [],
 'adjectival_modifiers_per_clause': 2.0,
 'adjectival_modifiers': ['sfeervolle', 'van de stad'],
 'coordinated_constituents_per_clause': 0.0,
 'coordinated_constituents': [],
 'pronouns_first_person': [],
 'pronouns_second_person': [],
 'pronouns_third_person': [],
 'humans': []}
```

### Visualization in Jupyter Notebook (Binder)

To visualize your readability analysis, you can use [this notebook](https://mybinder.org/v2/gh/vanboefer/lint_ii/HEAD?urlpath=%2Fdoc%2Ftree%2Flint_ii_demo.ipynb).

*Note: The Binder notebook takes a while to build (~2 minutes). Alternatively, you can download the repo and set up a conda environment to run the notebook locally.*

## What is LiNT-II?

**LiNT-II** is a Python implementation of **LiNT** (*Leesbaar­heids­instrument voor Nederlandse Teksten*), a readability assessment tool that analyzes Dutch texts and estimates their difficulty.

### Features used in the formula

LiNT-II readability score is based on 4 features:

Feature | Description
--- | ---
**word frequency** | Mean word frequency of all the content words in the text (excluding proper nouns). <br>➡ Less frequent words make a text more difficult.
**syntactic dependency length** | Syntactic dependency length (SDL) is the number of words between a syntactic head and its dependent (e.g., verb-subject). We take the biggest SDL in each sentence, and calculate their mean value for the whole text. <br>➡ Bigger SDL's make a text more difficult.
**content words per clause** | Mean number of content words per clause. <br>➡ Larger number of content words indicates dense information and makes a text more difficult.
**proportion concrete nouns** | Mean proportion of concrete nouns out of all the nouns in the text. <br>➡ Smaller proportion of concrete nouns (i.e. many abstract nouns) makes a text more difficult.

#### Definitions

- ***Content words*** are words that possess semantic content and contribute to the meaning of the sentence. We consider a word as a content word if it belongs to one of the following [part-of-speech (POS)](https://universaldependencies.org/u/pos/): nouns (NOUN), proper nouns (PROPN), lexical verbs (VERB), adjectives (ADJ), or if it's a manner adverb (based on a [custom list](./src/lint_ii/linguistic_data/data/manner_adverbs_20251017.parquet)).
- ***Clause***: A clause is a group of words that contains a subject and a verb, functioning as a part of a sentence. In this library, the number of clauses is determined by the number of finite verbs (= verbs that show tense) in the sentence.

### LiNT-II score

The readability score is calculated based on the following formula:

```
LiNT-II score = 

  100 - (
      - 4.30
      + (17.31 * word frequency)
      - (1.62  * syntactic dependency length)
      - (2.54  * content words per clause)
      + (15.95 * proportion concrete nouns)
  )
```

The formula's coefficients were estimated using a linear regression model fitted on empirical reading comprehension data from high school students. For more information about the regression analysis, see [here](./regression_data_and_results).

### Difficulty levels

LiNT-II scores are mapped to 4 difficulty levels. For each level, it is estimated which percentage of adult Dutch readers have difficulty understanding texts on this level.

Score | Difficulty level | Proportion of adults who have difficulty understanding this level
--- | --- | ---
[0-34) | 1 | 14%
[34-46) | 2 | 29%
[46-58) | 3 | 53%
[58-100] | 4 | 78%

For more information, please refer to the [LiNT-II documentation](https://vanboefer.github.io/lint_ii/).

### Additional features

LiNT-II outputs additional linguistic features, which are not part of the formula, but can be relevant for readability.

Feature | Description | Release
--- | --- | ---
**sentence length** | The number of words in a sentence, excluding punctuation. | v0.1.1
**pronouns** | All the pronouns in the text, categorized into 1st / 2nd / 3rd person. | v0.1.1
**passives** | Passive voice constructions. <br>Example: *Het boek **is gepubliceerd** nadat de auteur was overleden.* "The book **was published** after the author's death" | v0.1.1
**subordinate clauses** | A subordinate clause cannot stand alone as a complete sentence and relies on a main clause for its meaning. It adds additional information to the main clause. <br>Example: *Mijn broer, **die in Leuven woont**, is morgen jarig.* "My brother, **who lives in Leuven**, has his birthday tomorrow." | v0.1.1
**mean clause length** | The number of words in a sentence, divided by the number of clauses in the sentence. | v0.1.2
**adjectival modifiers per clause** | The number of adjectival modifiers in a sentence, divided by the number of clauses in the sentence. Adjectival modifiers are words or phrases that describe nouns, providing additional information about them. <br>Example: *De man [**met hoed**] [**die daar loopt**] is mijn vriend.* "The man [**with the hat**] [**walking there**] is my friend." (Two adjectival modifiers; one clause).| v0.1.2
**coordinated constituents per clause** | Coordination is a syntactic structure that links two or more elements using words like "and", "or", "but". We count the number of coordinated constituents in a sentence (excluding coordinated verbs or clauses), divided by the number of clauses in the sentence. <br>Example: *Daar horen **Schotland**, [**Wales**] en [**Noord-Ierland**] ook bij.* "**Scotland**, **Wales**, and **Northern Ireland** are also part of it." (Two coordinated constituents; one clause. Note that the first conjunct - the head of the coordination, *Schotland* - is not counted.) | v0.1.2
**humans** | All the words that refer to people (including pronouns). | v0.1.2
**contextually new words** | Entities and situations that are new in the text, i.e. that were not mentioned in the preceding 50 words. | v0.1.2

The feature **contextually new words** is available on the `ReadabilityAnalysis` level. The other 8 additional features are available on a `SentenceAnalysis` level.

## Data and Licensing

LiNT-II **code** is licensed under the [EUPL-1.2](LICENSE).

The package also contains **linguistic data files based on third-party resources**. These files are **not covered by the EUPL** and are subject to their own terms, which **do not allow commercial use** without permission from the rights holders.

| Data | Files | Source | Terms |
| --- | --- | --- | --- |
| Word frequencies | `subtlex_wordfreq.parquet` | SUBTLEX-NL | CC BY-NC-SA 4.0 |
| Noun list (semantic types) | `nouns_sem_types_*.parquet` | Partly based on the Referentiebestand Nederlands (RBN) | See below |
| Other data | `manner_adverbs_*.parquet`, `measurement_units.parquet`, `subtlex_wordfreq_skiplist.parquet` | LiNT-II authors | EUPL-1.2 |

### SUBTLEX-NL

The word frequencies are derived from SUBTLEX-NL (Keuleers, Brysbaert & New, 2010), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). These files are distributed under the same licence. Commercial use requires permission from the SUBTLEX-NL authors (Marc Brysbaert, Ghent University).

> Keuleers, E., Brysbaert, M., & New, B. (2010). SUBTLEX-NL: A new measure for Dutch word frequency based on film subtitles. *Behavior Research Methods, 42*(3), 643–650. https://doi.org/10.3758/BRM.42.3.643

### Noun list

The noun list contains 92,757 nouns with their semantic type. It was originally based on the
Referentiebestand Nederlands (RBN), and has since been substantially extended and revised by the LiNT authors: 38,477 nouns also occur in the RBN, of which 23,240 have the same semantic type as in the RBN.

The RBN is made available by the Instituut voor de Nederlandse Taal (INT) under a non-commercial licence. We are in contact with the INT about the terms for distributing this list. **Do not use the noun list for commercial purposes**; for commercial use, please contact the [INT](https://ivdnt.org).

> Referentiebestand Nederlands - RBN (Version 2.0.1) (2014) [Data set]. Available at the Dutch Language Institute: http://hdl.handle.net/10032/tm-a2-n2

### Commercial use

LiNT-II score uses both word frequency and proportion of concrete nouns, and the formula's coefficients were fitted on these specific data files. Replacing the files changes the scores. **LiNT-II can therefore currently not be used for commercial purposes without permission from both rights holders.**

## Changelog

#### New in 0.1.5
- Added `click` as an explicit dependency. On Python 3.11, spaCy 3.7 declares only `typer`, and typer ≥0.13 moved `click` behind `typer-slim[standard]`, so `python -m spacy download` failed on a fresh install.

#### New in 0.1.4
- Clarified licensing of bundled data (SUBTLEX-NL, RBN-based noun list); no functional changes.

#### New in 0.1.3
- LiNT-II now supports Python 3.12 and Python 3.13; these versions install spaCy 3.8. We recommend using Python 3.11 and spaCy 3.7, if possible; see [here](./regression_data_and_results).

#### New in 0.1.2
- Added 5 new linguistic features (not used of the formula); see [here](#additional-features).
- Updated the `NOUN_DATA` list: the semantic type of words related to *kabinet/regering* (cabinet/government) was changed to `human`.

#### New in 0.1.1
- Added 4 new linguistic features (not used of the formula); see [here](#additional-features).
- Refactored return types: return `WordFeatures` instead of flattened text everywhere.

## References and Credits

### LiNT-II

LiNT-II was developed by [Jenia Kim](https://www.linkedin.com/in/jeniakim/) (Hogeschool Utrecht, VU Amsterdam), in collaboration with [Henk Pander Maat](https://www.uu.nl/medewerkers/HLWPanderMaat) (Utrecht University).

If you use this library, please cite as follows:

```
@software{lint_ii,
  author = {Kim, Jenia and Pander Maat, Henk},
  title = {{LiNT-II: readability assessment for Dutch}},
  year = {2025},
  url = {https://github.com/vanboefer/lint_ii},
  version = {0.1.5},
  note = {Python package}
}
```

- Special thanks to [Antal van den Bosch](https://www.uu.nl/staff/APJvandenBosch) (Utrecht University) for setting up and facilitating the collaboration.
- Special thanks to [Lawrence Vriend](https://github.com/lcvriend) for his work on the **LiNT-II Visualizer** and other invaluable help with the code.
- The code for LiNT-II was inspired by a spaCy implementation of LiNT by the City of Amsterdam: [alletaal-lint](https://github.com/Amsterdam/alletaal-lint).

### Original LiNT

The first version of LiNT was developed in the NWO project *Toward a validated reading level tool for Dutch* (2012-2017). Later versions were developed in the *Digital Humanities Lab* of Utrecht University.

More details about the original LiNT can be found on:

- [LiNT (Utrecht University)](https://lint.hum.uu.nl/home)
- [LiNT (Gebruiker Centraal)](https://www.gebruikercentraal.nl/hulpmiddelen/lint-leesbaarheidsinstrument-voor-nederlandse-teksten/)

The readability research on which LiNT is based is described in the [PhD thesis of Suzanne Kleijn](https://lint.hum.uu.nl/assets/kleijn-2018.pdf) (English) and in [Pander Maat et al. 2023](https://www.aup-online.com/content/journals/10.5117/TVT2023.3.002.MAAT) (Dutch). Please cite as follows:

```
@article{pander2023lint,
  title={{LiNT}: een leesbaarheidsformule en een leesbaarheidsinstrument},
  author={Pander Maat, Henk and Kleijn, Suzanne and Frissen, Servaas},
  journal={Tijdschrift voor Taalbeheersing},
  volume={45},
  number={1},
  pages={2--39},
  year={2023},
  publisher={Amsterdam University Press Amsterdam}
}
```

```
@phdthesis{kleijn2018clozing,
  title={Clozing in on readability: How linguistic features affect and predict text comprehension and on-line processing},
  author={Kleijn, Suzanne},
  year={2018},
  school={Utrecht University}
}
```
