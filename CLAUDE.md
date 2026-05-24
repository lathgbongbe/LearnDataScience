# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A teaching collection of IPython/Jupyter notebooks covering four data-science techniques: Linear Regression, Logistic Regression, Random Forests, and K-Means Clustering. The notebooks **are** the product; the `.py` files in `notebooks/` are small helper libraries the notebooks import, not standalone programs.

The codebase predates Python 3 — `notebooks/linreg.py` uses `print "..."` (Py2 syntax) and `notebooks/logreg.py:fz` calls bare `exp` without importing it. Treat the helpers as historical artifacts; fix them only when a notebook you're actively touching breaks.

## Running

From the repo root:

```bash
cd notebooks
ipython notebook --pylab=inline   # legacy; `jupyter notebook` also works
```

All notebooks read data with paths relative to `notebooks/` (e.g. `pd.read_csv('../datasets/loanf.csv')`), so the working directory must be `notebooks/`. There is no test suite, no linter, and no build.

## Layout and naming conventions

The notebook filenames encode topic and role — preserve this scheme when adding files:

- Prefix letter = topic: **A** Linear Regression, **B** Logistic Regression, **C** Random Forests, **D** K-Means, **Z** appendix/tour.
- Number = role: **1** Overview (theory), **2** Data Exploration (wrangling), **3** Analysis (modeling). Subletters (`B1a`) are supplements.
- **W** prefix = Worksheet — a code-skeleton companion to the same-letter notebook (e.g. `WA2` shadows `A2`). Worksheets are meant to be run interactively by learners, so keep prose minimal there.

Other directories:

- `datasets/` — checked-in CSVs/XLS used directly by the notebooks. `loanf.csv` / `loansData.csv` (Lending Club) drive A/B; `samsung/` and `ucihar/` (Human Activity Recognition) drive C; `UN*.csv` / `countries.csv` drive D.
- `notebooks/{linreg,logreg,randomforests,kmeans}.py` — per-topic helper modules imported by the corresponding letter-prefixed notebooks. Add new helpers to the matching file, not a new top-level module.
- `notebooks/figs/` and `notebooks/images/` — prerendered figures embedded in the markdown cells. Regenerate via the notebook that produced them rather than editing in place.
- `notebooks/mknbindex.py` — regenerates `notebooks/NotebookIndex.md` by globbing `*.ipynb`. Run it after adding or renaming notebooks: `cd notebooks && python mknbindex.py`. Note it uses `urllib.quote` (Py2 only).
- `styles/custom.css` — IPython Notebook front-end CSS; only relevant if you're rendering with the legacy notebook server.

## When editing notebooks

- Keep paths relative to `notebooks/` (`../datasets/...`, `../styles/...`). Don't introduce absolute paths.
- The numbered series (`A1 → A2 → A3`) is read in order — a change in `A2`'s cleaned dataset shape will break `A3` and `WA3`. Trace forward before refactoring data prep.
- If you regenerate `NotebookIndex.md` manually, follow the existing one-line-per-notebook `[title](nbviewer URL)` format so `mknbindex.py` output stays diff-friendly.

## Token optimization for assistants

Several notebooks are huge — most of the bytes are embedded base64 PNG outputs, not code. Reading them whole wastes context fast.

- Worst offenders (size on disk): `WA1` ~528KB, `A2` / `WA2` ~225KB each, `Z0` ~185KB, `D3` / `WD3` ~135KB. Also `datasets/income.csv` ~4MB and the `samsung/` / `ucihar/` HAR data.
- To explore a notebook cheaply, use `jupyter nbconvert --to script --stdout "notebooks/A2. Linear Regression - Data Exploration - Lending Club.ipynb"` (or `--to markdown`) via Bash — this strips outputs and gives you just the code/prose.
- For the small per-topic helpers (`linreg.py`, `logreg.py`, `randomforests.py`, `kmeans.py`, all under ~270 lines), `Read` the whole file.
- For CSV datasets, use `head` / `wc -l` via Bash to learn schema and row count before any full read; large CSVs almost never need to be loaded into context.
- The `figs/` and `images/` PNGs are referenced by markdown cells but rarely need to be opened — check filenames via `ls` first.
