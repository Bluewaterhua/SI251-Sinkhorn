# Revisiting Sinkhorn Distances under a Fixed Iteration Budget

SI251, Fall 2026. Open `report/report.pdf` for the English report. We use the [course preprint](https://arxiv.org/abs/1306.0895v1), in particular its Eq. (2), Algorithm 1 and Figures 2–5. Section numbers below refer to our report. This directory contains the research and writing materials. Edit only `report/team.tex` to supply the registered group and names before submission.

## Quick verification

Run from the folder containing `run.py`. The experiments used Python 3.11.3, NumPy 2.2.6, SciPy 1.16.3, POT 0.9.6.post1, scikit-learn 1.6.1 and Matplotlib 3.10.3 on an Apple M2 Pro with 16 GB RAM. All computations used the CPU.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py check
python code/test_core.py
```

On Windows use `py -3.11 -m venv .venv` and `.venv\Scripts\activate.bat` in Command Prompt. After installation the checks need no download. Use ordinary Python with assertions enabled. The archive check only requires NumPy. It reselects the transport parameters from saved validation scores, checks fold sizes, LP comparisons, disjoint image IDs, score rankings, stopping allocations and per-pair errors, and compares data-derived LaTeX inputs. The five solver tests also cover sparse histograms, exact cancellation, the theoretical bounds and the compacted allocation. They use tiny synthetic examples.

## Recompute the main extension

```sh
python run.py extension
```

This reruns the two initial batches and 20 additional batches of 512 pairs each at h = 9. It saves new CSVs to `rerun/results/`, leaving the archived results unchanged. In `matched_summary.csv`, each row is an equal-work comparison. The row for budget 20 compares fixed 20 with adaptive 15/23. The row for 21 compares fixed 21 with 15/25. Each sweep costs two kernel products. Scoring adds another two per pair to each adaptive policy. Both policies have the same final readout. The extension computes all stopping times to inspect counterfactual errors. Wall times come separately from `budget.py`, which implements actual early stopping.

## Full reproduction

```sh
python run.py all --workers 4 --work rerun
```

This is CPU intensive. The exact matrix alone solves 4,498,500 unordered pairs. Allow several GB of free storage for cached NumPy blocks. The process starts by retrieving the [Keras MNIST archive](https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz) and checking SHA-256. To work offline, place the original file in `rerun/cache/mnist.npz`. The optional environment variable `SINKHORN_CACHE` redirects the cache. Image data and large intermediate matrices are omitted from the distribution. Matrix construction resumes from complete row blocks if interrupted. Use a fresh work directory and cache after modifying the data or solver. The script sets one BLAS thread per process. The worker option applies to the LP matrix. New timings will vary with hardware, load and package versions.

The full command runs the scripts in dependency order, regenerates measurements and diagnostic plots in the specified work directory, and checks the resulting tables. The supplied paper and Illustrator figures stay fixed so new timings never silently replace observations in the report. The exact-matrix code uses POT's pinned Cython network-simplex interface. We cross-check it against 96 unreduced public `ot.emd2` calls.

## Reading the evidence

| Report | Source files in results/ | What to inspect |
| --- | --- | --- |
| §§1–2 | validation.csv, bias_bounds.csv, residual_bounds.csv | Library agreement, bias bound and the scale of the residual certificate |
| §3 | gap.csv, speed.csv, large.csv, speed_1252_10.csv, timing_check.csv | EMD gaps and separate setup / solve measurements |
| §§4–5 | seven_methods.csv, seven_summary.csv, folds.csv, cv_*.csv, emd_check.csv | All 168 outer scores, pairwise wins, validation choices and exact solver checks |
| §5 | ind_sensitivity.csv, cv_IND_variants.csv, preprocessing.csv, area_9.csv, area_11.csv | Kernel normalization and image conversion checks |
| §§6–7 | budget*.csv, transfer_check.csv, matched.csv | Pilot choices, timings, random controls and matched budgets |
| §§7–8 | matched_pairs.csv, matched_summary.csv | 11,264 per-pair records. Only batches 2–21 enter the additional 20-batch summary |

The earlier `classification.csv` covers Sinkhorn and the four classical methods. `seven_methods.csv` adds raw IND and EMD. The normalized IND variants are diagnostics only. All methods use identical outer splits. Both the diagonal shift and candidate distance quantiles are computed on each full outer training block. The validation score selects parameters. In ties we keep the first entry in grid order. No official MNIST test images are used.

A single seed-251 permutation of training IDs supplies zero-based, half-open ranges. Classification uses [0,3000), the exact-cost comparison [3000,3080), the two initial allocation batches [3100,4124) and [5000,6024), and the additional batches [6024,26504). Within an allocation batch, the first 512 images pair in order with the second 512. Ratios in per-pair tables are proportions. A suffix of `_pct` denotes percent and `_pp` denotes percentage points. Raw times are seconds unless marked `_ms`.

## Report and artwork

Compile `report/report.tex` twice with pdfLaTeX from `report/`. All sections, numeric inputs, six vector figures and the supplied NeurIPS 2026 style are included. The figure geometry source is `artwork/layout.py`. Run it from the project copy to regenerate the coordinate JSON files from saved observations. `artwork/trace_mnist.py /path/to/mnist.npz` recreates the two digit illustration tables. The editable AI files are in `artwork/illustrator/`. The JSX drawing body expects the Illustrator wrapper to supply a blank, correctly named document and its matching JSON. Each layer is named. Use a separate working copy for edits.

The plotting script in `code/` generates diagnostic plots for numeric comparison. The published layout uses the vector exports in `report/figures/`. The code in `report_values.py` builds the numerical contrasts and two tables. For a new experiment, review the new numbers, manual prose, plots and timing summaries together before updating the paper.
