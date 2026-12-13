# Same Text, Different Verdicts: GPTZero 5.0's False Positives Depend on Translation and Passage Boundary

*Technical report · 2026-12-13 · Preliminary results from a paired-translation and passage-length study. Comments welcome via GitHub issues.*

Data: [`data/paired-13.csv`](data/paired-13.csv) · [`data/length-series.csv`](data/length-series.csv) · [`data/pilot-data.csv`](data/pilot-data.csv) · [`data/api-validation-summary.json`](data/api-validation-summary.json) · Reproduction: [`reproduce.md`](reproduce.md)

## Abstract

AI-text detectors are increasingly used to make high-stakes decisions, so false positives matter. GPTZero 5.0 ships with a public bounty for real human writing that the detector wrongly labels as AI, and its known-case list includes "Euclidean Geometry." This study asks a narrower question: when the same human text is changed in ways that preserve its content, does GPTZero 5.0's verdict stay the same?

I ran two controlled experiments. First, the same thirteen propositions from Euclid's *Elements* (XI.2, 3, 4, 8, 9, 11, 20, 22, 23, 26, 31, 33, 38) in two English translations — David E. Joyce's modern online translation (1997/2002) and Thomas L. Heath's 1908 translation. At the first 340 words, Joyce's XI.23 and XI.33 are classified as AI with 100% probability; Heath's versions of the same propositions are classified as human at 4.4% and 2.4% AI. The other eleven pairs are human in both translations. All observed false positives in this sample are translation-specific.

Second, I varied the passage length while keeping the opening words identical. Joyce's XI.23 is AI at 340 and 750 words, but human at 300, 500, and 1000 words. Joyce's XI.33 is AI at 300 and 340 words, but human at 500. In an 1895 algebra textbook, a 300-word window is AI at 100% and a 370-word window is AI at 88%, but the same openings extended to 750 words are human (7.3% and 8.7%).

These are preliminary results from a small study, not a benchmark. But they suggest that a GPTZero verdict is not a stable property of a human text. It depends on the translation, the edition, and where the passage boundary falls. Detector evaluations and bounty submissions that fix only the content are measuring a moving target.

## 1. Why this matters

False positives are the most concrete harm an AI detector can cause: a human writer is told that their work looks machine-generated. GPTZero's response is unusually direct. Its 5.0 bounty pays for verifiably human, pre-2020 English text that the model still flags as AI. The bounty's two tiers — 300 words for $100, 750 words for the $1,000 first prize — assume that a qualifying passage is a property of the text.

The known-case list includes "Euclidean Geometry." A natural reading is that something about geometry — formal definitions, repeated letters, short deductive steps — trips the detector. But "Euclidean Geometry" is not a single text. It is a family of editions and translations. If the verdict depends on which translation is scanned, the category label is hiding the real variable.

This matters for three audiences:

- **Detector developers** need to know whether a failure is about content or surface form. The fix is different in each case.
- **Researchers** benchmarking detectors across domains need to control for edition, translation, and passage length, or they may attribute a translation or boundary effect to a subject area.
- **Users** — teachers, editors, admissions staff — need to know that "the same passage" can receive different verdicts depending on which edition and how many words they paste.

## 2. Data and method

Euclid's *Elements* is well suited to a paired design. The propositions are short, self-contained, and have been translated into English many times. I used two public translations:

- **Joyce (1997/2002).** David E. Joyce's English translation, published on Clark University's website, dated 1997 and 2002, and archived by the Wayback Machine.
- **Heath (1908).** Thomas L. Heath's translation, *The Thirteen Books of Euclid's Elements* (Cambridge University Press, 1908; Dover reprint 1956), accessed through the Perseus Digital Library and the Internet Archive scan.

I selected thirteen propositions for which both translations contain at least 340 words: XI.2, 3, 4, 8, 9, 11, 20, 22, 23, 26, 31, 33, and 38. For each, I took the first 340 words starting at the proposition heading and submitted the passage to GPTZero 5.0 through the web dashboard (model reported as 5.0b). The Heath text was cleaned only for typography: spaces inserted before punctuation by the Perseus markup were removed. Word order and word forms were not changed.

To check that the dashboard results were not an artifact of the web interface, all 67 unique windows were re-run through the official GPTZero API (`POST https://api.gptzero.me/v2/predict/text`, header `x-api-key`) on 2026-12-13. The API reported the same model (`2026-11-04-base`, neat version `5.0b`). The 67 texts produced 0 class mismatches; the largest absolute difference in `completely_generated_prob` was 0.0227 (Euclid XI.23 at 300 words, 0.314 dashboard vs 0.337 API), and the mean absolute difference was 0.0011. The API values are included as extra columns in both data files.

For the length experiment, I kept the opening words identical and varied the window length: 300, 340, 500, 750, and 1000 words where the source allowed. This was done for the Euclid propositions and for two passages from Wallace C. Boyden's *A First Book in Algebra* (1895; Project Gutenberg #13309).

## 3. Results

### 3.1 Translation pairs

At 340 words, eleven of the thirteen pairs are human in both translations. The two exceptions are XI.23 and XI.33:

| Proposition | Joyce AI probability | Heath AI probability | Joyce class | Heath class |
| --- | ---: | ---: | --- | --- |
| XI.2 | 0.000 | 0.039 | human | human |
| XI.3 | 0.000 | 0.095 | human | human |
| XI.4 | 0.013 | 0.002 | human | human |
| XI.8 | 0.189 | 0.384 | human | human |
| XI.9 | 0.000 | 0.037 | human | human |
| XI.11 | 0.026 | 0.001 | human | human |
| XI.20 | 0.003 | 0.044 | human | human |
| XI.22 | 0.181 | 0.253 | human | human |
| **XI.23** | **1.000** | **0.044** | **ai** | human |
| XI.26 | 0.185 | 0.019 | human | human |
| XI.31 | 0.084 | 0.031 | human | human |
| **XI.33** | **1.000** | **0.024** | **ai** | human |
| XI.38 | 0.013 | 0.011 | human | human |

The pattern is simple: the two passages that trigger a false positive in Joyce's translation do not trigger it in Heath's. The other eleven propositions do not trigger it in either. The effect is not a marginal shift in probability; it is a change of predicted class.

With only two discordant pairs, this is a case series, not a statistically significant translation effect. But the direction is consistent: all observed false positives are on the Joyce side, and the effect size is large (100% versus 2–4%).

### 3.2 Passage length and boundary

The same instability appears when the content is held fixed and only the amount of context changes.

**Euclid XI.23 (Joyce).** The first 340 and 750 words are classified as AI, but the first 300, 500, and 1000 words are classified as human:

| Words | Joyce XI.23 | Heath XI.23 |
| ---: | ---: | ---: |
| 300 | 0.314 (human) | 0.034 (human) |
| 340 | **1.000 (ai)** | 0.044 (human) |
| 500 | 0.486 (human) | 0.152 (human) |
| 750 | **1.000 (ai)** | 0.168 (human) |
| 1000 | 0.216 (human) | 0.101 (human) |

**Euclid XI.33.** Joyce is AI at 300 and 340 words, but human at 500; Heath is human at both available lengths:

| Words | Joyce XI.33 | Heath XI.33 |
| ---: | ---: | ---: |
| 300 | **1.000 (ai)** | 0.008 (human) |
| 340 | **1.000 (ai)** | 0.024 (human) |
| 500 | 0.338 (human) | — |

**Algebra textbook.** A 300-word window and a 370-word window are AI; the same openings extended to 750 words are human:

| Words | Algebra, start at 1111 | Algebra, start at 1753 |
| ---: | ---: | ---: |
| 300 | **1.000 (ai)** | 0.044 (human) |
| 340 | **1.000 (ai)** | — |
| 370 | — | **0.883 (ai)** |
| 500 | 0.241 (human) | 0.470 (ai class, below 75%) |
| 750 | 0.073 (human) | 0.087 (human) |
| 1000 | 0.170 (human) | 0.031 (human) |

The verdict is not a monotonic function of length. It changes direction at specific boundaries. For Joyce XI.23, the same text is AI at 340 and 750 but human at 300, 500, and 1000. For the algebra passage starting at 1753, only the 370-word window clears the 75% threshold; 300 words is human and 500 words is borderline.

## 4. What could explain it

Two mechanisms are plausible, and they are not mutually exclusive.

**Translation style.** Joyce's translation is late-20th-century scholarly English: explicit connectives ("therefore," "since," "but"), full sentences, standardized punctuation, and a modern editorial voice. Heath's 1908 translation is older, more compressed, and differently punctuated, with bracketed cross-references. A detector trained to separate human from machine text may associate the modern, standardized, evenly edited register with the kind of prose language models produce. That would be a systematic bias, not a one-off bug.

**Boundary and aggregation.** The document-level score is not a simple average of local sentence scores. Adding a human-sounding tail can dilute or override a locally flagged passage. The non-monotonic length curves suggest that the model's decision depends on where the window ends, not just on how much text is present.

Simple surface features do not explain the two Joyce hits. In the 340-word windows, the two AI-classified propositions do not stand out on sentence length, connective density, or type-token ratio. A qualitative comparison suggests that the hits contain dense chains of short equality statements ("AB is equal to LO," "therefore the angle ABC is equal to the angle LOM"), but this is a hypothesis for follow-up work, not a demonstrated mechanism.

## 5. Limitations

This is a pilot, and the limitations are real:

- **Small sample.** Thirteen propositions, one work, two discordant pairs. The translation result is suggestive, not conclusive.
- **Not perfectly aligned.** The first 340 words of two translations cover approximately, not exactly, the same span of the proof. Longer windows and sentence-level alignment would tighten the comparison.
- **Translation is not only style.** Editions differ in notes, terminology, punctuation, and sometimes content. The feature analysis is meant to separate these, but it cannot eliminate them.
- **One model version.** The scans used the GPTZero 5.0b dashboard. The same 67 texts were re-run through the official API on 2026-12-13 (model `2026-11-04-base`, neat `5.0b`); class labels matched on all 67, with a maximum absolute probability difference of 0.0227. Other model versions may behave differently.
- **Typography normalization.** The Heath text required removal of spaces inserted before punctuation by the digital edition's markup. This does not change words or order, but it is a modification of the raw digital text and should be disclosed.
- **Known-category overlap.** Euclid is already on GPTZero's known-case list. The finding should be judged as a mechanism study, not as a novel false-positive domain.

## 6. Next steps

The immediate plan is to expand the paired corpus:

1. More Euclid propositions, including Books I–X, in Joyce and Heath.
2. A 300/340/500/750/1000-word length series for every paired passage, so the length effect can be estimated rather than illustrated.
3. Paired passages from Homer (Chapman vs Butler vs a modern public-domain translation), Virgil (Dryden vs a modern public-domain translation), Plato (Jowett vs a modern public-domain translation), and the Bible (KJV vs the World English Bible).
4. Sentence-level alignment and feature extraction, with paired differences and confidence intervals.
5. A public write-up with data, code, and scan links, citing GPTZero's 5.0 paper (arXiv:2602.13042).

If the effect holds, the headline is compact enough for a general audience: **the same theorem can be 100% AI in one translation and 2% AI in another; the same passage can be AI at 340 words and human at 500.** That is a useful fact for anyone who uses, builds, or evaluates AI detectors.

## Data files

- `data/paired-13.csv` — 13 paired Euclid propositions at 340 words: Joyce and Heath AI probabilities, predicted class, public GPTZero scan links, and the API re-run values.
- `data/length-series.csv` — 57 windows across Euclid and the 1895 algebra textbook, with length, starting word, AI probability, predicted class, scan link, and the API re-run values. The 370-word row at start 1753 is the exact window used in the false-positive submission.
- `data/pilot-data.csv` — the original 12-row pilot, kept for provenance.
- `data/api-validation-summary.json` — machine-readable summary of the API re-run: endpoint, model version, number of texts, class mismatches, and probability differences.

## Reproducibility

- Joyce translation: <http://aleph0.clarku.edu/~djoyce/java/elements/bookXI/propXI23.html> (pages dated 1997, 2002; Wayback snapshot 2017-03-10).
- Heath translation: <https://archive.org/details/thirteenbookseu03heibgoog> (Cambridge University Press, 1908; Perseus digital text).
- GPTZero scans: see the CSV files in this repository for the full list of public share links.
- Model reported by the dashboard: GPTZero 5.0b. Scans performed 2026-12-13. The API re-run reported model `2026-11-04-base`, neat version `5.0b`.
- Step-by-step reproduction notes: [`reproduce.md`](reproduce.md).

## Revision history

- **2026-12-13 (rev. 2).** Re-ran all unique windows through the official GPTZero API; added API columns and `api-validation-summary.json`. Corrected the algebra window at start 1753 from "340 words" to "370 words" and added that exact 370-word row to `length-series.csv`; the dashboard and API both score it 0.883 (AI). The earlier count of "56 windows" referred to the length series before this row was added; the file now has 57.

*This draft is preliminary and is shared for discussion. It is not affiliated with or endorsed by GPTZero.*
