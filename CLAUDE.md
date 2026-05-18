# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An educational data-science course delivered as IPython notebooks plus the datasets they use. Four topics, each taught from theory through to results: Linear Regression, Logistic Regression, Random Forests, K-Means Clustering. There is no application to build or test — the deliverable is the notebooks themselves.

## Notebook naming scheme — the primary structure

The `notebooks/` filenames encode the entire curriculum; learn this before navigating:

- **Letter = topic:** `A` Linear Regression, `B` Logistic Regression, `C` Random Forests, `D` K-Means. `Z` = standalone material (IPython tour, plotting appendix).
- **Number = stage:** `1` Overview (theory for the math-wary), `2` Data Exploration (real-world data wrangling), `3` Analysis (applying the technique). A lowercase suffix (e.g. `B1a`) is supplementary material.
- **`W` prefix = Worksheet:** the same lesson with prose/answers stripped down to mostly code, for hands-on iteration. `WA4` / `WC4` are "Data Cleanup" worksheets.

`notebooks/A0. Before You Begin.ipynb` is the entry point.

## Running

Legacy IPython Notebook, no requirements file. Per the README, install a bundled distribution (Anaconda or EPD Free) rather than pip-installing pieces, then:

```
cd notebooks
ipython notebook --pylab=inline
```

Notebooks must run from `notebooks/`: support modules are imported as plain names and datasets are read via the relative path `../datasets/...`.

## Legacy stack — read before editing

This is a **Python 2** codebase using **IPython Notebook nbformat 3** (note the `worksheets` key in the `.ipynb` JSON, and the `--pylab=inline` startup). It does not run unmodified on modern Python 3 / JupyterLab. Concrete Python-2-isms:

- `linreg.py` uses `print "..."` statement syntax.
- `mknbindex.py` uses `urllib.quote` (Python 2 location).

When asked to "fix" or "run" a notebook, surface this constraint rather than silently rewriting it for Python 3 — porting changes pedagogical output and is a project-wide decision.

## How the pieces fit

- **`notebooks/{linreg,logreg,kmeans,randomforests}.py`** — per-topic support libraries imported by the matching notebooks (plotting helpers, data loaders, worked snippets). Compiled `.pyc` files are committed alongside them. Edit the topic's `.py` to change behavior shared across that topic's notebooks.
- **`notebooks/mknbindex.py`** — regenerates `notebooks/NotebookIndex.md` from the `.ipynb` filenames; run it from inside `notebooks/`. Note the index in `NotebookIndex.md` and the hand-maintained notebook list in `README.md` can drift out of sync — neither is authoritative over the actual files.
- **`datasets/`** — Lending Club loan data (`loanf.csv`, `loansData.csv`, …) drives the A/B regression lessons; UN country economic indicators (`UN*.csv`, `countries.csv`) drive the D clustering lessons; UCI Human Activity Recognition / Samsung accelerometer data (`datasets/ucihar/`, `datasets/samsung/`) drives the C random-forest lessons. `iris`, `income`, `hunger` support assorted examples.
- **`styles/`** — `custom.css`, `matplotlibrc`, `bmh_matplotlibrc.json` provide consistent notebook and plot styling.

## Licensing

Content is largely copyright Alpine Data Labs via the Open Data Science Training project (opendst.org); see `LICENSE.txt`. Preserve attribution when editing notebook prose.
