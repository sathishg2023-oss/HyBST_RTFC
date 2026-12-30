# HyBST_RTFC Reproducibility Package

This repository contains a clean reference notebook for reproducing the HyBST_RTFC traffic-flow forecasting experiments described in the associated manuscript.

## Contents

- `HyBST_RTFC_Reproducibility.ipynb` — cleaned notebook with model definition, leakage-safe preprocessing, training/evaluation functions, reviewer-driven experiment stages, checkpointing, and result export.
- `requirements.txt` — supporting Python packages. Use the PyTorch/CUDA build supplied by the selected accelerator environment rather than replacing it blindly.
- `REPRODUCIBILITY_NOTES.md` — protocol, dataset, output, and reporting notes.

## Datasets

The notebook expects these six benchmark files:

| Dataset | Expected file |
|---|---|
| PEMS03 | `PEMS03.npz` |
| PEMS04 | `PEMS04.npz` |
| PEMS07 | `PEMS07.npz` |
| PEMS08 | `PEMS08.npz` |
| METR-LA | `metr-la.h5` |
| PEMS-BAY | `pems-bay.h5` |

The notebook searches recursively under `/kaggle/input` for these filenames. If multiple copies exist or the intended source uses a different filename, edit `DATASET_PATH_OVERRIDES` in the configuration cell. Dataset files are not included in this repository; users must obtain them from their authoritative dataset providers and comply with their terms.

## Primary experimental protocol

- Input length: 24 time steps.
- Forecast horizon: 12 time steps.
- Chronological split: 70% train / 15% validation / 15% test.
- Standardization statistics and missing-value fill statistics are learned from the training interval only.
- Target metrics use the original-observation validity mask.
- Main experiment seeds: `42`, `43`, `44`.
- Optimizer: AdamW.
- Scheduler: CosineAnnealingWarmRestarts.
- Early stopping: validation loss, patience 10.
- Default batch size: 32; hidden dimension: 64; dropout: 0.10; learning rate: 3e-4; weight decay: 1e-4; Top-K: 20; maximum epochs: 60.

The configuration can be changed, but any deviation from the manuscript protocol must be recorded and must not be mixed into the same reported result table without explanation.

## Run on Kaggle

1. Create a Kaggle notebook and attach the six datasets as input datasets.
2. Select a GPU accelerator.
3. Import `HyBST_RTFC_Reproducibility.ipynb`.
4. Run the setup, data, architecture, loss, and training-definition cells in order.
5. Verify the discovered dataset paths.
6. Set the relevant `RUN_*` flag to `True` in the configuration cell. All expensive stages are disabled by default to prevent accidental long runs.
7. Execute the corresponding experiment cell.
8. Preserve `/kaggle/working/HyBST_RTFC_Reproducibility` between sessions. Download it or publish it as a private Kaggle Dataset, then attach/restore it when resuming.

## Output structure

The notebook writes:

- `checkpoints/` — best and last resumable model checkpoints.
- `results/` — per-run JSON records and aggregated CSV tables.
- `logs/` — training histories and run manifest.
- `plots/` — adjacency visualizations and diagnostic plots.
- `baselines/` — SOTA baseline provenance manifest and any separately verified baseline artifacts.

A JSON `null` denotes an undefined metric (for example, MAPE when no valid target exceeds its threshold); it must not be interpreted as zero.

## Reviewer-requested experiments represented

- Main six-dataset evaluation with three seeds.
- Component ablations on PEMS08 and METR-LA.
- Compound-loss sensitivity for alpha values 0, 0.3, 0.6, and 1.0.
- Full 3 x 3 input-window/forecast-horizon sensitivity.
- Direct multi-horizon versus recursive one-step forecasting.
- SAGCM adjacency diagnostics and synchronized latency/memory profiling.
- Five SOTA baseline provenance slots.

**Important SOTA limitation:** Graph WaveNet, AGCRN, MTGNN, PDFormer, and STAEformer are not claimed as reproduced by this notebook. The notebook records their official repository locations and provides a provenance manifest. Their official implementations must be pinned to immutable commits, adapted to a common protocol transparently, executed, and verified before any comparative numbers are reported.

## Methodological interpretation

- SAGCM learns a global, sample-independent adaptive feature adjacency. It is not a time-varying or input-conditioned dynamic graph.
- The current graph is defined over retained input features/variables. Do not identify graph nodes as physical road sensors unless the source dataset's feature ordering is independently verified.
- Top-K edge-index aggregation is sparse, but pairwise affinity construction and Top-K selection remain quadratic in feature count.
- The positional encoding is relative sequence position; it is not a time-of-day encoding because validated timestamps are not provided by the supplied archives.

## Reproducibility and reporting

Record the repository commit, dataset source/version, Kaggle accelerator, Python/PyTorch/CUDA versions, all configuration values, random seeds, and the exact output files used for every manuscript table. Report mean and standard deviation across the independent runs actually completed. Do not fill missing baseline or experiment results with published values unless they are explicitly separated and labelled as non-controlled literature comparisons.
