# AI-MedLeafX leakage-free benchmark

Code and data splits for: Pandey TK, Dwivedi M, Rai D, Patel SK. "Lightweight and Explainable Deep Learning for Joint Species and Disease Identification of Medicinal Plant Leaves: A Leakage-Free Benchmark on the AI-MedLeafX Dataset" (submitted to Journal of Plant Diseases and Protection).

## Contents
- `AI-MedLeafX_Experiments_with_Leakage_Test.ipynb` – complete pipeline (Google Colab): duplicate screening, stratified split, training of MobileNetV2, EfficientNet-B0, ResNet50 and DenseNet121, evaluation, McNemar tests, CPU latency, Grad-CAM, leakage experiment
- `split_train.csv`, `split_val.csv`, `split_test.csv` – the fixed 70/15/15 split (seed 42) used for all models
- `duplicate_check.csv` – every group flagged by perceptual hashing, with pixel difference and visual verification (`Same` = Y/N)

## Data
The images are not included. Download AI-MedLeafX (Ferdous et al. 2025) from Mendeley Data: https://doi.org/10.17632/zz7r5y4dc6.1 (CC BY 4.0).

## How to run
Open the notebook in Google Colab, select a T4 GPU, set `ZIP_PATH` and `OUT_DIR` in Step 2, and run the cells in order.

## Contact
Tushar Kumar Pandey, Dr. Rajendra Prasad Central Agricultural University, Pusa, India – tushar.pandey@rpcau.ac.in
