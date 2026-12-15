# Flapping-wing dynamics model comparison

Build from the repository root with a TeX installation that includes pdfLaTeX, BibTeX and latexmk.

```sh
latexmk -pdf main.tex
```

The output is `main.pdf`. In VS Code, open `main.tex` and select the latexmk recipe in LaTeX Workshop.

Section V uses the figures in `figures/` and defines Tables III–V in `sections/5.results.tex`. The snippets in `alternatives/` are excluded from the build. LaTeX assigns figure numbers in document order.

| Model | Color |
| --- | --- |
| MLP | `#667585` |
| GRU | `#165F90` |
| LSTM | `#CE592A` |
| TCN | `#007965` |
| Transformer | `#A22D6B` |
