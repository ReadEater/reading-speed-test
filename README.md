---
license: cc-by-4.0
language:
- en
pretty_name: "Reading speed and comprehension: results of an online reading test in English, Russian and Spanish"
size_categories:
- n<1K
tags:
- reading-speed
- reading-comprehension
- words-per-minute
- silent-reading
- reading-test
- education
configs:
- config_name: results
  data_files: "speed-test.csv"
  default: true
---

# Reading speed and comprehension: results of an online reading test in English, Russian and Spanish

How much readers understand on their first online reading speed test and what changes for those who repeat it. Medians and shares for whole groups, 27 January to 25 December 2026. Speed is reported both raw and adjusted for comprehension.

Edition 2026-12. Author: Andrew Damian. Published by [ReadEater](https://readeater.com/). Source page: https://readeater.com/research/speed-test

## Main results

**First test.** One reader in four (25.9%) answered every question correctly. Another 41.7% got more than half right but not all, and 32.3% got half or fewer. The median speed was 205.5 words per minute. After adjusting for comprehension, the median was 149.

**Readers who repeated the test.** Their first test against their latest one:

| Readers with | Median speed, words per minute | Median effective speed | Comprehension rose | Comprehension fell |
|---|---|---|---|---|
| 5 or more tests | 209 → 213 | 185 → 183 | 45% | 20.5% |
| 10 or more tests | 216 → 225 | 197 → 188 | 45.9% | 15.3% |

Median speed changed little, and median effective speed did not rise. At the same time, more readers improved their comprehension score than lost ground. The shares count readers and the medians describe the middle of the group, so the two can move in different directions.

## How the test works

The test shows one text from a set of 97. Each text exists in English, Russian and Spanish. The reader then answers questions about it, about six per text, with four answer options each.

- **Speed** is counted in standard words: 5 characters in English and Spanish, 6 in Russian.
- **Effective speed** is speed × (share of correct answers − 0.25) / 0.75. The 0.25 removes lucky guesses, so someone who guesses every answer scores about zero.
- **Comprehension rose or fell** means the latest test differs from the first by at least 10 percentage points in the share of correct answers.

## What is left out

Our own team and test accounts, attempts flagged as anomalies, tests without questions, and results outside 50 to 1,200 words per minute. A group of fewer than 30 readers is not reported.

## How to read the numbers

- **Self-selected readers.** These people chose a reading trainer. They are not a sample of any country or age group.
- **Coarse comprehension scale.** With about six questions, one answer moves the score by roughly 17 points.
- **No control group.** Part of any change may come from getting used to the test, and readers who kept testing may differ from those who stopped.
- **Languages are pooled.** The file does not split results by language.
- **Group results only.** The file holds shares and medians for whole groups and nothing about any single person. Group sizes are not published.
- **A snapshot.** The web page recalculates its numbers as new tests come in, so they may differ slightly from this edition.

## Files

- `speed-test.csv`: 17 rows, 4 columns

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source with a link:

> Andrew Damian, ReadEater (2026). Reading speed and comprehension: results of an online reading test in English, Russian and Spanish. Edition 2026-12. https://readeater.com/research/speed-test https://doi.org/10.5281/zenodo.25626810
