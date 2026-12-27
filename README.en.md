# OpenCV exercises

[Türkçe](README.md) · **English**

25 short Python scripts I wrote while learning image processing with OpenCV. Each file shows one topic,
from reading an image to thresholding, edge detection and live camera video. File names and comments are
mostly in Turkish.

![Output of four scripts: thresholding, morphological gradient, corner detection and drawing](gorseller/ornek-ciktilar.png)

*Left to right: `thresholding.py`, `morphological.py`, `corner-detection.py`, `cizim-fonksiyonlari.py`.*

## Running

```bash
pip install opencv-python numpy matplotlib
```

Run the scripts from the root of the repository, because they read their images from `gorseller/`:

```bash
python filtreler/thresholding.py
```

Image windows close with any key, video and camera windows with `q`.

## Contents

**`temel/`**: first steps with an image

| File | Topic |
|---|---|
| `resim-okuma-gosterme-kaydetme.py` | Reading, showing and saving an image |
| `temel-islemler.py` | Image size, reading and changing the colour of one pixel |
| `goruntu-mantigi.py` | Seeing that an image is a table of numbers, on a 10x10 pixel example |
| `roi.py` | Cutting out a region of the image (ROI) |
| `renk-uzayi.py` | Converting between BGR, RGB, HSV and grey |
| `window-resize.py` | Resizing to a fixed size |
| `aspect-ratio.py` | Resizing without breaking the aspect ratio |

**`cizim/`**: drawing on an image

| File | Topic |
|---|---|
| `cizim-fonksiyonlari.py` | Line, rectangle, circle, polygon and ellipse |
| `yazi-yazdirma.py` | Writing text on an image |
| `trackbar.py` | Mixing a colour with sliders |

**`donusumler/`**: combining and moving images

| File | Topic |
|---|---|
| `resimleri-toplama.py` | Adding two images |
| `agirlikli-toplama.py` | Blending two images with weights |
| `bitwise.py` | AND, OR, XOR and NOT |
| `matrix.py` | Shifting an image |
| `resmi-dondurme.py` | Rotating an image |

**`filtreler/`**: cleaning and analysis

| File | Topic |
|---|---|
| `smoothing-images.py` | Average, Gaussian, median and bilateral blur |
| `thresholding.py` | Fixed and adaptive thresholding |
| `morphological.py` | Erosion, dilation, opening, closing, gradient and top hat |
| `histogram.py` | Histogram of the colour channels |
| `corner-detection.py` | Finding corner points |

**`video-kamera/`**: moving images

| File | Topic | Source |
|---|---|---|
| `video-okuma-izleme.py` | Reading video frame by frame | webcam |
| `video-kaydetme.py` | Saving the camera to `webcam.mp4` | webcam |
| `renk-uzayi-video.py` | Playing a video in grey | `antalya.mp4` |
| `canny-edge-detection.py` | Canny edges on live video | webcam |
| `body-mask.py` | Tuning an HSV range with sliders to get a mask | webcam |

## What came next

With what I learned here I first wrote [two scripts that count blood cells](https://github.com/seelimsenn/OpenCV_Proje),
then turned them into [a measured project](https://github.com/seelimsenn/blood-cell-counter).
