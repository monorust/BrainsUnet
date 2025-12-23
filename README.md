# BrainsUnet

UNet-based 3D brain MRI segmentation (TensorFlow / Keras).

This repo contains a small example pipeline for preprocessing MRI volumes, a 3D UNet model and a training script. The implementation uses TensorFlow / Keras and expects NIfTI inputs that are prepared into NumPy arrays by the preprocessing step.

Repository layout
- `modules/unet.py` — 3D UNet model definition.
- `modules/train.py` — training script (uses the processed NumPy data).
- `modules/data.py` — preprocessing script that prepares .npy images and masks.
- `requirements.txt` — project dependencies for pip.

Quick overview
- The preprocessing script expects raw NIfTI files in `TrainingData/raw/` organized so each case contains T2, T1ce, FLAIR and segmentation (`*t2.nii`, `*t1ce.nii`, `*flair.nii`, `*seg.nii`). It converts them to 3D NumPy arrays and writes them to:

	- `TrainingData/raw/images/` (image_*.npy)
	- `TrainingData/raw/masks/` (mask_*.npy — one-hot encoded)

	Then it creates a split under `TrainingData/processed/` with `train/` and `valid/` subfolders.

Install

1. Create and activate a virtual environment (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
```

2. Install dependencies from `requirements.txt`:

```powershell
pip install -r requirements.txt
```

Notes: the `segmentation-models-3D` package may require additional system packages or a specific TensorFlow version; pick a TF release compatible with your GPU drivers if you plan to train on GPU.

Run the pipeline

1) Preprocess raw NIfTI files into NumPy arrays (creates `TrainingData/processed/`):

```powershell
python -m modules.data
```

2) Train the model (uses the processed `TrainingData/processed/` folders):

```powershell
python -m modules.train
```

The training script saves the final model to `SavedModels/brats.hdf5` and will plot training/validation loss and accuracy.