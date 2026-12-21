# Steam StyleGAN

![Examples of generated Steam banners](https://raw.githubusercontent.com/wiki/woctezuma/steam-stylegan/img/generated_banners.jpg)

The goal of this [Google Colab](https://colab.research.google.com/) notebook is to capture the distribution of Steam banners and sample with a StyleGAN.

## Legacy runtime

This notebook preserves the original StyleGAN1 implementation and its checkpoints. The pinned source requires 64-bit Python 3.6, TensorFlow 1.10 or newer in the 1.x series, CUDA 9 or newer, and cuDNN 7.3.1 or newer.

Current Colab runtimes use newer Python and TensorFlow versions and cannot run this TensorFlow 1.x workflow. Use a legacy Colab runtime if one is available. For local training, use the pinned StyleGAN source directly with the versions above; the notebook's Drive mounting and FID paths are Colab-specific. The notebook's preflight cell stops with an explicit error instead of attempting an incompatible installation.

## Usage

1. Acquire the data, either as preprocessed TFRecords or as raw images from a snapshot such as `128x128.zip` in [another of my repositories](https://github.com/woctezuma/download-steam-banners-data).
2. Open [`StyleGAN.ipynb`][StyleGAN] in a compatible legacy Colab runtime. Mount Google Drive and run the preflight, folder, and pinned-source cells.
3. Edit the **Training configuration** cell. The values are applied directly to the pinned training module before `train.main()` runs. `learning_rate` and `minibatch_size` apply at 128×128 resolution; other progressive-growing stages retain the pinned defaults.
4. Place raw images in `My Drive/data/128x128`, or place existing TFRecords in `My Drive/datasets/stylegan`. The dataset cell reuses valid TFRecords and otherwise runs `dataset_tool.py`.
5. Run the training cell. Results, logs, image snapshots, and network checkpoints are written directly to `My Drive/checkpoints/<run-id>` throughout training; no end-of-run copy is required.
6. Run the generation cells to create an image grid in `My Drive/generated`. By default, the latest checkpoint is selected; set `generation_checkpoint` to use a specific `.pkl` file.

[![Open In Colab][colab-badge]][StyleGAN]

### Resume training

Set the following values in the configuration cell. `resume_run_id` accepts a run ID, run directory, or network `.pkl`; `resume_snapshot = None` selects the latest snapshot. Set `resume_kimg` to the checkpoint's progress in thousands of images and `total_kimg` to a larger value.

```python
resume_run_id = '/content/gdrive/My Drive/checkpoints/00009-sgan-steam-1gpu'
resume_snapshot = None
resume_kimg = 3524.0
resume_time = 0.0
total_kimg = 25000.0
```

Leave `resume_run_id = None` to start from scratch. Resume settings are passed to the training function directly; editing the cloned source is not necessary.

### Smoke test

Set `smoke_test = True` before running the training cell. This performs one generator/discriminator iteration at 128×128 resolution with minibatch size four, a one-image snapshot grid, and FID disabled. It creates a real `-smoke` run directory under `My Drive/checkpoints`. Set `smoke_test = False` for normal training.

### FID

FID (Frechet Inception Distance) is enabled by default. Place `inception_v3_features.pkl` in the Google Drive root, or set `compute_fid = False` to disable it. The smoke test always disables FID.

## Results

The dataset consists of 31,723 Steam banners with RGB channels and resized from 460x215 to 128x128 resolution.
Pre-processed data, as `.tfrecords` files, can be downloaded from [Google Drive](https://drive.google.com/open?id=1CZxtfwbCmrDqIlSvi_3BTxtaLAAIRp-o).

A StyleGAN model was trained on 3,524,000 images, with a decreasing mini-batch size, which is about 111 epochs.
A checkpoint of the network can be downloaded from [Google Drive](https://drive.google.com/open?id=1BQr7lFiHkx_WFmiyqIcd1m6XAFJNZFOh).

Caveat: training was manually stopped after roughly 1 day, using 1 Tesla K80 GPU in the cloud.
Based on the [expected training times](https://github.com/NVlabs/stylegan#training-networks) for 1024x1024, 512x512 and 256x256 images, 9 days of computation time might be required to get the best results for 128x128 images.

### Generated Steam banners

Results obtained with different numbers of images seen during training are shown [on the Wiki](https://github.com/woctezuma/steam-stylegan/wiki).

A grid of generated Steam banners after 3,524 kimg:
![Generated Steam banners after 3,524 kimg](https://github.com/woctezuma/steam-stylegan/wiki/images_steam_stylegan/fakes003524.jpg)

### Real Steam banners

A grid of real Steam banners:
![Real Steam banners](https://github.com/woctezuma/steam-stylegan/wiki/reals.jpg)

## References

-   StyleGAN2:
    -   [StyleGAN2](https://github.com/NVlabs/stylegan2)
    -   [Steam-StyleGAN2](https://github.com/woctezuma/steam-stylegan2)
-   StyleGAN:
    -   [StyleGAN1](https://github.com/NVlabs/stylegan)
-   DCGAN:
    -   [Steam-DCGAN](https://github.com/woctezuma/google-colab)

<!-- Definitions -->

[StyleGAN]: <https://colab.research.google.com/github/woctezuma/steam-stylegan/blob/master/StyleGAN.ipynb>

[colab-badge]: <https://colab.research.google.com/assets/colab-badge.svg>
