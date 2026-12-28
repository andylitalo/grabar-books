# Ճաշոց Գիրք (Jerusalem, 1967): layout and machine draft

The Ճաշոց Գիրք (St. James press, Jerusalem, 1967; 828 PDF pages, text on PDF pp.7–824),
read by [grabar-ocr](https://github.com/andylitalo/grabar-ocr): every line's box on the
page with a stable line id, and an unchecked machine reading of every line.

## Licence

The printed edition is in the public domain. What this folder holds (the layout, the line
ids and the draft) is under **CC BY-NC 4.0**: see [`LICENSE`](LICENSE).

The OCR was produced with Calfa's models (`hye-calfa-n`, `paddle-calfa-tiny` and the
`hye-open-ocr` line layout), all CC BY-NC 4.0. When reusing this material, credit both
grabar-ocr and Calfa for the OCR: "OCR by Calfa (hye-calfa-n, paddle-calfa-tiny)."

## Citing a line

Every line has an id: `p101.035` is PDF page 101, line 35. Outside this book, prefix the
book's key: `ch:p101.035`. Cite a line by its id, not by a file's path or a line number in
a file: ids don't change when files move or the text is corrected.

## `draft/`: the machine draft, for reading

One Markdown file per PDF page (`page_0101.md`), lines in reading order, each after its
line id. **It is an unchecked machine draft: nobody has checked any of it.**

- Each line is Gemini's reading of the line's image. The 47 lines it gave no usable
  reading for show _(no machine reading)_, and the 8 whose box changed after the run
  show _(not read yet)_. On 83% of the lines (60,430 of 72,803), Gemini's reading matched
  one of the two Calfa OCR engines' (the book-wide run's count). On the lines where it
  did, typed lines measure its accuracy: of the 110 typed lines among them, 1 was wrong in
  its letters (one-sided 95% upper bound 4.2%), and 7 counting marks and punctuation
  (upper 11.6%) (`audit/`, the plan's stage-0 estimate). Check the page image before
  relying on a line.
- The draft is built from the layout, not from the labeler: lines retired or corrected in
  the labeler still show here as the machine read them, until a draft is built from the
  labeler's export.
- Gemini's reading is shown as the labeler prefills it: with the `՚ի` rule, and the book's
  abbreviation mark, read `"`, written `՛՛`.
- Decorations are not lines: the 38 rules, engravings and border bands the layout had
  boxed as text were deleted from it (2026-12-22), found as lines whose Gemini reading has
  no letter and no digit, or 1–3 letters in a box far wider or taller than its letters,
  and each checked by eye. Their ids are retired. So are the 17 sheet signatures boxed
  as lines of their own (`7`, `50` in part 1; `2*` … `46•` in part 2: the gathering's
  number at the page foot, every 8th page). A signature the layout didn't box, or one
  inside a text line's box, stays as it is.
- Each page's heading gives its PDF page and its printed number. The book has two
  paginations, read from its running headers: part 1 is PDF 7–424, printed 1–418; part 2
  is PDF 427–824, printed 1–398; PDF 425–426 are blank (grabar-ocr `books/chashots.py`).
- Written by grabar-ocr's `experiments/chashots_pilot/make_draft.py`.

## `data/`: the layout (no line-by-line review)

This folder is the Ճաշոց's data root for grabar-ocr (its `books/books.toml`: `chashots`).
The tools that read and write it, and how to run them, are in
[grabar-ocr](https://github.com/andylitalo/grabar-ocr).

The grabar-ocr layout of every page, as the code wrote it, unreviewed: the `paddle-filled`
baseline's hashes (`lineseg_survey/paddle-filled/baseline_sha256.json`), its automatic
reviews (`reviews/`: page number, drop capitals, unclip), `verified_lines/` (lines, ids,
polygons, the page's number in its pagination), `regions/`, `drop_caps/`. Page renders and
PDFs, crops and the run's working files are not here.

The baseline's 818 page hashes are published, but 815 of its pages are withheld until the
book's final release, because they carry an engine's reading of each line.

`audit/`: the review plan (group sizes, audit rounds, error bounds and the release bar),
fixed before any line was drawn.

The layout was re-derived on 2026-12-22 (grabar-ocr, multi-book step 3): every page's
number is its pagination's, and 80 pages whose running header the first run took for a
text line now mark it as the page number, so their lines are numbered from 001 again.
Every other line keeps its id and region.

The answers (typed lines) stay private. The line groups and the raw engine readings join
this folder with the book's final release. `outputs.jsonl` lists the run's raw outputs
(path, sha256, size).

## The run

The OCR, 2026-12-21 → 22, from grabar-ocr `exp/chashots-pilot` at `c50d4a4` (PR #155, its
pilot README, "The book-wide run"): Paddle line layout, the Calfa engines `tess-calfa-n`
and `paddle-calfa-tiny`, then Gemini `gemini-4-carbon` (prompt `jv4`, low-res images,
batch API). Cost $41.69.
