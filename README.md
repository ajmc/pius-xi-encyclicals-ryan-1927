# The Encyclicals of Pius XI, translated by James H. Ryan (1927): a corrected text from three scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762105.svg)](https://doi.org/10.5281/zenodo.24762105)

The first nine encyclicals of Pope Pius XI (1922–1926), in the translation of James H. Ryan of the Catholic University of America, with his introduction on the Pope's life and the opening years of his pontificate:

- *Ubi Arcano* (1922), on the peace of Christ in the kingdom of Christ;
- *Rerum Omnium* (1923), on St. Francis de Sales;
- *Studiorum Ducem* (1923), on St. Thomas Aquinas;
- *Ecclesiam Dei* (1923), on St. Josaphat;
- *Maximam Gravissimamque* (1924), on the French diocesan associations;
- *Quas Primas* (1925), instituting the feast of Christ the King;
- *Rerum Ecclesiae* (1926), on the missions;
- *Rite Expiatis* (1926), on St. Francis of Assisi;
- *Iniquis Afflictisque* (1926), on the persecution of the Church in Mexico.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 72,000 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, and breaks words across lines. You can read the scans, but you cannot easily search, quote, reuse or
study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. The edition, the scans and every step of the method are
recorded below, so the text can be checked against the page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** In December 2026 no corrected text of Ryan's translation was found, on Project Gutenberg, Wikisource or elsewhere. The English translations of these encyclicals on the Vatican's website are different translations, and are not in the public domain.

## Source

- **Edition:** *The Encyclicals of Pius XI*, introduction and translation by James H. Ryan (St. Louis: B. Herder Book Co., 1927). Published in 1927, it is in the public domain in the United States.
- **Scans** on the Internet Archive:
  - https://archive.org/details/encyclicalsofpiu0000jame
  - https://archive.org/details/bwb_S0-BXU-226
  - https://archive.org/details/bwb_W6-BAL-622

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters` (the introduction and the nine encyclicals), each with `title`, `subtitle` (the Latin title and year) and `paragraphs` |
| `book.txt` | The same, as plain text |

## Method

The introduction and each encyclical (headed "ENCYCLICAL OF PIUS XI" in the book) were found in each scan. Running heads, page numbers and library stamps were removed, and words broken across lines rejoined. The OCR of the three scans was then compared word by word, an encyclical at a time: where the scans disagree, the reading that is more often a real word is kept. Ryan's own note says he left out the regulations for the French diocesan associations and the prayer to St. Thomas appended to *Studiorum Ducem*; they are not in the book.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `encyclicalsofpiu0000jame` | 1.65% |
| The Internet Archive's OCR of scan `bwb_S0-BXU-226` | 1.65% |
| The Internet Archive's OCR of scan `bwb_W6-BAL-622` | 1.60% |
| **This text** | **0.24%** |

This is a rough upper bound on the errors: it also counts Latin words and names. The scans' OCR also includes the preface, contents and index.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- Ryan's preface, the table of contents and the index are not included. Page numbers are not recorded.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762105](https://doi.org/10.5281/zenodo.24762105), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762106](https://doi.org/10.5281/zenodo.24762106)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request.

## Licence

The book is in the public domain in the United States.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
