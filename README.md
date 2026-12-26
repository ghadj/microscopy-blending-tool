# Microscopy Blending Tool

A small desktop app that blends two grayscale microscopy images into one colour image, with one image in the blue channel and the other in the green.

**Tool** · 2024 · Python · Tkinter · MIT · Archived

![A cell with the nucleus in blue and the cell body in green](./screenshots/sample-output.png)

*Sample output: one grayscale image in the blue channel, the other in the green.*

## Overview

Fluorescence microscopy often records each stain as a separate grayscale image, for example one for the nucleus and one for the cell body. This app loads two such images, places one in the blue channel and the other in the green channel of an RGB image, and saves the result.

![The app window with two loaded images and the blended result](./screenshots/app.png)

## Getting started

### Requirements

- Python 3 with Tkinter
- NumPy and Pillow (see `requirements.txt`)

### Install and run

```bash
git clone https://github.com/ghadj/microscopy-blending-tool.git
cd microscopy-blending-tool
pip install -r requirements.txt
cd src
python app.py
```

### Use

1. **Load Image (B)** and **Load Image (G)**: choose the two grayscale images.
2. **Process Images**: blend them. Click a thumbnail to see it full size.
3. **Save Processed Image**: choose a file name. The app saves the blended image and each channel on its own (`_BLUE` and `_GREEN` added to the name), at 300 dpi.

Two sample images are in `input/`.

## Repository structure

```
src/
  app.py           the Tkinter app
  image_utils.py   loading, blending and saving images
  enums.py         RGB channel names
  constants.py     export resolution
input/             two sample microscopy images
screenshots/       images used in this README
```

## Context

Developed in 2024 as a quick personal project for a friend.

## License

[MIT](LICENSE) © 2024 Georgios Hadjiantonis
