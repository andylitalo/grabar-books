# grabar-books

The text of Classical Armenian (Grabar) books digitized with
[grabar-ocr](https://github.com/andylitalo/grabar-ocr), one folder per book: `books/<id>/`.

Each book's folder holds its layout (every line's box on the page, with a stable line id),
its data and its text, in the layout grabar-ocr's tools write under a book's root. Its
`BOOK.toml` names the book and the grabar-ocr commit it was last written from, and its
`README.md` says how its text was made. Cite a line by its id (such as `ch:p101.035`), not
by its path: ids don't change when files move.

## Licence

Everything here is under **CC BY-NC 4.0**: see [`LICENSE`](LICENSE). Each book's folder
carries the same file. The printed books are in the public domain; the licence covers the
digitization: the layout, the transcription and the corrections.

The OCR was produced with Calfa's models (`hye-calfa-n`, `paddle-calfa-tiny` and the
`hye-open-ocr` line layout), all CC BY-NC 4.0. When reusing this material, credit both
grabar-ocr and Calfa for the OCR: "OCR by Calfa (hye-calfa-n, paddle-calfa-tiny)."

## How books arrive

A book comes from grabar-ocr, in one commit of its own: `python -m books.publish <id>`
there copies the book's committed files into `books/<id>/` of a checkout of this repo,
after checking that every file may be public (grabar-ocr's
`docs/backlog/multi_book_repo.md`, "The guard").

## Before you push

Every push here publishes, so each clone must install the pre-push hook:

```sh
git config core.hooksPath .githooks
```

The hook runs grabar-ocr's check (`books.public_check`) on every commit being pushed, and
refuses the push when it fails. It needs, beside this clone, a grabar-ocr checkout with
its `books/` at `origin/main` and unchanged, and the private answers' clone. A GitHub
Action runs the same check after every push and on every pull request, without the
private clone, as a backstop.

Clone this repo as `grabar-books` beside grabar-ocr: grabar-ocr finds a book at
`../grabar-books/books/<id>`. To fetch one book only:

```sh
git clone --filter=blob:none --sparse <this repo's url> grabar-books
git -C grabar-books sparse-checkout set books/<id>
```
