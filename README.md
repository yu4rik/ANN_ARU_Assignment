# AI-Based Sudomotor Dysfunction Assessment Pipeline

This notebook implements a complete end-to-end backend AI pipeline for quantitative assessment of sudomotor dysfunction from Sudometrics (Neuropad) test card images.

### Pipeline Overview
1. **Geometric Correction & Normalisation** — ArUco-based perspective rectification and foot identification
2. **Pad Detection & Region Extraction** — Isolating the Neuropad colour region
3. **Pre-processing & Image Enhancement** — Colour correction, white balance, shadow removal
4. **CNN-Based Colour Segmentation** — MobileNetV2 fine-tuned encoder + custom segmentation head
5. **Probabilistic Sudomotor Assessment** — Risk score derived from colour area and intensity
6. **Model Explainability** — Grad-CAM heatmap overlays for clinical interpretability
7. **Reproducibility Evaluation** — Consistency testing across multiple captures
8. **Longitudinal Clinical Insight** — Discussion of trend analysis from repeated scans
