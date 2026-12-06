# Typed Decision Models for Language-Driven Agents: A Jev-Centered Survey (IEEE TPAMI Format)

This directory contains the complete IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) LaTeX source code and compiled PDF for Team 13's full survey paper (*Typed Decision Models for Language-Driven Agents: A Jev-Centered Survey of Methods, Applications, and Capability Boundaries*).

## Directory Structure

- `Team13_TPAMI_Survey.pdf` — Compiled 26-page IEEE TPAMI survey manuscript (107 verified references, 8 tables, 6 vector figures/algorithms).
- `main.tex` — Master IEEE TPAMI (`\documentclass[10pt,journal,compsoc,twoside]{IEEEtran}`) entry file.
- `references.bib` — Complete BibTeX bibliography formatted in official `IEEEabrv` / `IEEEtran.bst` style.
- `sections/` — Modular section sources (`sec1_intro.tex` through `sec9_open_conclusion.tex`).
- `figures/` — Self-contained TikZ/PGFPlots vector figures (`fig1_paradigm_timeline.tex` through `fig5_efficiency_transfer.tex`) and ruled reference algorithm (`fig6_algorithm.tex`).
- `Makefile` — Automated build script (`pdflatex` + `bibtex`).

## Building from Source

Requires a standard TeX Live distribution with `IEEEtran`, `pgfplots`, `tikz`, `algorithmic`, `booktabs`, `threeparttable`, `microtype`, and `hyperref`:

```bash
cd tpami_survey
make
make clean
```

This generates `Team13_TPAMI_Survey.pdf` in the current directory and cleans intermediate LaTeX auxiliary files.
