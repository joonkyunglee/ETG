# From Cook–Levin and diagonalization to Euclidean tensor geometry

Notes on Strassen's asymptotic spectrum of tensors, his duality theorem, the geometry of spectral points, and the complexity theory behind it. They are written as a guide to the 2026 paper *Euclidean geometry in the asymptotic spectrum of tensors*.

- [Print version (US Letter, PDF)](notes.pdf)
- [Phone version (100 × 190 mm pages, PDF)](notes-phone.pdf)
- [LaTeX source](notes.tex)

Direct links that always give the newest PDFs:

- https://github.com/joonkyunglee/ETG/raw/main/notes.pdf
- https://github.com/joonkyunglee/ETG/raw/main/notes-phone.pdf

The PDFs here are always the latest version: every update of `notes.tex` comes with both PDFs rebuilt from it. Editing `notes.tex` directly on GitHub also rebuilds them automatically, through the workflow in `.github/workflows/build.yml`.

To build them yourself:

```
latexmk -pdf notes.tex
latexmk -pdf notes-phone.tex
```

`notes-phone.tex` only switches on the phone layout and inputs `notes.tex`.
