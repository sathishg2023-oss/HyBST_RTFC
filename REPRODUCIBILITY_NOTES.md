# Reproducibility notes

## Random seeds

All independent training runs use the fixed seed set **42, 43, and 44**. The same seed set is applied consistently to the main six-dataset evaluation and the multi-seed ablation/sensitivity experiments where the corresponding stages are enabled.

## Protocol definition

The notebook's primary protocol uses 24 historical steps to forecast 12 future steps. Each dataset is split chronologically into 70% training, 15% validation, and 15% testing. Feature filtering, missing-value fill statistics, and standardization are fitted using training data only. The original-observation mask is propagated to target windows and used when computing evaluation metrics.

## Dataset representation

PEMS NPZ arrays may be two-dimensional or three-dimensional. Three-dimensional arrays are flattened across the final two axes into retained feature columns. The notebook does not assume that these flattened columns correspond one-to-one with physical sensors. Verify source metadata and feature order before making physical graph interpretations.

## Graph interpretation

SAGCM uses a globally learned, sample-independent adaptive adjacency. It is not input-conditioned or time-varying. The Top-K edge-index aggregation is sparse, while affinity construction and Top-K selection remain quadratic in the number of graph features.

## Results status

The notebook is an executable experiment framework. It does not contain new six-dataset results or official SOTA baseline measurements. The SOTA manifest is a tracking artifact only. Only executed, checkpoint-backed result files should be reported in the manuscript.

## Suggested GitHub repository layout

```text
HyBST_RTFC/
├── HyBST_RTFC_Reproducibility.ipynb
├── README.md
├── REPRODUCIBILITY_NOTES.md
├── requirements.txt
├── .gitignore
└── results/                 # optional: upload only verified, non-sensitive outputs
```
