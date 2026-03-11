# Dataset Documentation

## Source

All patches are derived from the built-in `camera` grayscale image from scikit-image
(`skimage.data.camera()`). No external download is required.

## How It Is Used

- `task_2_1.ipynb` extracts 5,000 random 8×8 patches using `extract_patches_2d`,
  applies zero-centering and L2 normalization, then saves:
  - `data/patches_train.npy` — 4,000 training patches, shape (4000, 64)
  - `data/patches_test.npy` — 1,000 test patches, shape (1000, 64)

- All subsequent notebooks (`task_2_2`, `task_2_3`, `task_3_1`, `task_3_2`) load
  from these saved `.npy` files. Run `task_2_1.ipynb` first.

## Preprocessing Applied

1. Flatten each 8×8 patch to a 64-dimensional vector
2. Subtract per-patch mean pixel value (zero-center)
3. Divide by L2 norm (unit sphere normalization)
4. 80/20 train/test split with random_state=42

## For task_3_2 (Failure Mode)

A synthetic 512×512 checkerboard image is generated programmatically within
`task_3_2.ipynb`. No file needs to be downloaded.
