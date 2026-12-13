# Reproduction notes

This report is a small, transparent pilot. Everything here can be checked from public sources and public GPTZero share links.

## 1. Sources

### Joyce translation

David E. Joyce's English translation of Euclid's *Elements*, Clark University:

- Book XI, Proposition 23: <http://aleph0.clarku.edu/~djoyce/java/elements/bookXI/propXI23.html>
- The other propositions follow the same URL pattern: `propXI<n>.html`.
- Pages are dated 1997 and 2002. A Wayback snapshot of XI.23: <https://web.archive.org/web/20170310122033/http://aleph0.clarku.edu:80/~djoyce/java/elements/bookXI/propXI23.html>

### Heath translation

Thomas L. Heath, *The Thirteen Books of Euclid's Elements*, Cambridge University Press, 1908 (Dover reprint 1956):

- Internet Archive scan: <https://archive.org/details/thirteenbookseu03heibgoog>
- The text used here was read from the Perseus Digital Library's digital edition (Dover 1956 reprint of the 1908 translation), pages around vol. 3, pp. 280–420.
- Perseus citation pattern:
  `http://data.perseus.org/citations/urn:cts:greekLit:tlg1799.tlg001.perseus-eng1:3.<page>`

### Algebra textbook

Wallace C. Boyden, *A First Book in Algebra*, 1895. Project Gutenberg eBook #13309:

- Book page: <https://www.gutenberg.org/ebooks/13309>
- PDF: <https://www.gutenberg.org/files/13309/13309-pdf.pdf>

## 2. Text extraction

- Joyce pages: the HTML theorem block was converted to plain text; line breaks were removed.
- Heath pages: the Perseus `div.text` content was concatenated in page order, then cleaned only for typography:
  - spaces inserted before punctuation by the Perseus markup were removed (`" ,"` → `","`);
  - bracketed cross-references such as `[ XI. 22 ]` were normalized to `[XI.22]`.
  - Word order and word forms were not changed.
- Algebra PDF: text extracted with `pypdf`; the Gutenberg header and footer were removed.

## 3. Windows

For a window of length *L* starting at word *s* (1-indexed), the text is the whitespace-delimited words from *s* to *s + L - 1*, joined with single spaces. For the paired Euclid comparison, *s* = 1 and *L* = 340. For the length series, *s* = 1 and *L* ∈ {300, 340, 500, 750, 1000}. For the algebra length series, *s* ∈ {1111, 1753} and *L* ∈ {300, 340, 500, 750, 1000}.

## 4. Scanning

The passages were submitted to GPTZero 5.0 through the logged-in web dashboard, which reported model **5.0b** on 2026-12-13. Each result has a public share link of the form:

`https://gptzero.me/share/s/<scanId>`

The CSV files in `data/` contain the scan link for every row. The reported fields are:

- `ai_prob` — GPTZero's `completely_generated_prob` for the document;
- `predicted_class` — `ai`, `human`, or `mixed`;
- the public share link.

No API key or private account information is included.

### API re-run (2026-12-13)

Every unique text was also submitted through the official GPTZero API:

```bash
curl -sS https://api.gptzero.me/v2/predict/text \
  -H "content-type: application/json" \
  -H "x-api-key: $GPTZERO_API_KEY" \
  --data '{"document":"<the exact passage>"}'
```

The response's `documents[0].completely_generated_prob` and `documents[0].predicted_class` are recorded in the `*_api_ai_prob` / `*_api_class` columns of the two data files. The API reported model `2026-11-04-base` (neat version `5.0b`). Results: 67 unique texts, 0 class mismatches, maximum absolute probability difference 0.0227, mean absolute difference 0.0011. The machine-readable summary is `data/api-validation-summary.json`.

The 370-word algebra row at start word 1753 is the exact passage used in the false-positive submission; it is redundant with the earlier 300/500/750/1000 length series and was added to the CSV in this revision.

## 5. Which rows matter

- The translation comparison is `data/paired-13.csv`: 13 propositions, 340 words each, two translations.
- The length comparison is `data/length-series.csv`: 57 windows across the Euclid propositions and the algebra textbook.
- `data/pilot-data.csv` is the original 12-row pilot; it is redundant with the two files above and is kept for provenance.

## 6. Caveats

- The two translations are not sentence-aligned; the first 340 words cover approximately, not exactly, the same span.
- The Heath text is a digital edition and required the typography cleanup described above.
- Only one model version (5.0b) was tested, on one day. The dashboard and API results agreed on all 67 unique texts; the largest probability difference was 0.0227.
- The paired sample is small: 13 propositions, 2 discordant pairs. Treat the translation result as a case series, not a population estimate.

If you rerun this, record the model version and the exact date alongside each scan link. Detector behaviour can change between versions.
