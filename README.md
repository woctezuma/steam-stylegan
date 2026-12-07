# Steam StyleGAN

![Examples of generated Steam banners](https://raw.githubusercontent.com/wiki/woctezuma/steam-stylegan/img/generated_banners.jpg)

The goal of this [Google Colab](https://colab.research.google.com/) notebook is to capture the distribution of Steam banners and sample with a StyleGAN.

## Usage

-   Acquire the data, e.g. as a snapshot called `128x128.zip` in [another of my repositories](https://github.com/woctezuma/download-steam-banners-data),
-   Run [`StyleGAN.ipynb`][StyleGAN] to train a StyleGAN.
[![Open In Colab][colab-badge]][StyleGAN]
-   Adjust hyperparameters in the **Configuration** cell of the notebook (total kimg, learning rate, minibatch size, snapshot intervals),
-   To resume training from a checkpoint, edit `training/training_loop.py` in the cloned repository. Checkpoints are automatically copied to Google Drive after each run for persistence across Colab sessions.

NB: Place `inception_v3_features.pkl` in your Google Drive root so that FID (Frechet Inception Distance) can be computed during training.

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
