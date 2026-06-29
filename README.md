# FD-AID: AI-driven Forensic Diagnosis Platform

**FD-AID** is a general-purpose, AI-powered platform for forensic IHC whole-slide image analysis and multi-marker integration. No programming is required — the entire workflow from raw SVS slides to diagnostic models runs through a standalone graphical application.

## Key Features

- **Adaptive patch selection** – Automatically determines the optimal number of patches per slide.
- **Quantitative feature extraction** – 36 hand-crafted features per patch, aggregated to slide level.
- **Multi-model training** – 30 classifiers with cross-validation; best model auto-selected.
- **Multi-marker fusion** – Mean, AUC-weighted, excess AUC-weighted, and Stacking LR strategies.
- **Interpretability** – SHAP summary and bar plots for feature importance.
- **User-friendly GUI** – Single-file executable, no installation or dependencies.

## Installation

1. Download `FD-AID.exe` from [Releases](https://github.com/cxlcoc/FD-AID/releases).
2. Double-click to run.
3. If a `VCRUNTIME140.dll` error appears, install the [VC++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## Quick Start

### Single-Marker Mode
1. **Adaptive K Calculation** – Select Control/Experiment folders, choose output directory, and start.
2. **Model Training** – Check desired models, start training; best model is auto-saved.
3. **Diagnosis** – Load the saved model, select new SVS slides, and obtain predictions with confidence scores.

### Multi-Marker Mode
Check "Multi-Marker Mode" at the top, then follow the same three steps to obtain a fused multi-marker diagnosis.

## Output Files

- `best_model.joblib` – Best single-marker model
- `multi_marker_model.joblib` – Fused multi-marker model
- `adaptive_k_summary.txt` – K-value summary
- `plots/` – Coverage curves, SHAP plots, etc.

## Citation

If you use FD-AID in your research, please cite the corresponding paper (link will be updated upon publication).

## License & Disclaimer

This project is open-sourced under the [MIT License](LICENSE). The software is provided for research and forensic decision-support purposes only and does not replace expert pathological judgment.

## Support 

Please report issues via [GitHub Issues](https://github.com/cxlcoc/FD-AID/issues).
