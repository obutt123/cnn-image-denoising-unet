# CNN Image Denoising with U-Net (PyTorch)

Trains a U-Net convolutional neural network to remove Gaussian noise from images using the STL10 dataset.

## Contents

- `cnn-image-denoising-unet.ipynb` — U-Net model, MSE loss, optimizer, training loop, testing loop, and denoising visualizations
- `assets/stl10_dataset.png` — dataset sample overview
- `best_model.pth` — trained weights (if included)

## Dataset

STL10 (96×96 images, 10 classes).

- Mirror: [STL-10 (binary files) — Kaggle](https://www.kaggle.com/datasets/pratt3000/stl10-binary-files)
- `torchvision` downloads the same STL10 archive automatically at runtime into `dataset_ex2/`; dataset files are not stored in the repository.
## Run

```bash
pip install -r requirements.txt
jupyter notebook cnn-image-denoising-unet.ipynb