# HandPD Lightweight Baselines (CNN / RF / XGBoost)

Minimal, reproducible baselines for Parkinson’s detection from **hand-drawn Meander/Spiral** images.  
Single-folder, notebook-free: `run.py`, `data.py`, `models.py`, `train.py`, `utils.py`.  
All figures/metrics are **saved to disk**.

## Structure
```text
.
├─ run.py          # Main CLI
├─ data.py         # Download & DataLoader
├─ models.py       # Small 1-ch ConvNet
├─ train.py        # Train/Eval for CNN / RF / XGB
└─ utils.py        # Seed, device, save CM/preview, JSON utils
```

## Setup (quick)
```bash
# Conda (recommended)
conda create -n handpd python=3.10 -y
conda activate handpd
pip install torch torchvision numpy matplotlib tqdm scikit-learn xgboost Pillow
```

## Quickstart
```bash
# 1) Download dataset into ./data/Handpd
python src/run.py --download

# 2) Run baselines on Meander
python src/run.py --dataset Meander --models cnn rf xgb --epochs 5 --img_size 28 --output_dir outputs/meander

# 3) Run on Spiral
python srcrun.py --dataset Spiral --models cnn xgb  --epochs 5 --img_size 28 --output_dir outputs/spiral
```

Outputs: `metrics_*.json`, `cm_*.png`, `preds_*.csv`, `sample_preview.png`, `run_config.json`.