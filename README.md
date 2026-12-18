# Image Editing Application (Python)

A desktop image editing application built with **Python**, **Tkinter**, and **Pillow**. It provides basic adjustments, filters, color effects, resizing, and text overlays through a graphical interface.

> Note: The application UI is currently in Turkish.

## Features

- **Open & Save:** Load `PNG`, `JPG`, `JPEG`, `GIF`, and `BMP` images and export as `PNG`, `JPG`, or `BMP`
- **Image Adjustments:** Live sliders for brightness, contrast, and sharpness (`0.0` to `2.0`)
- **Color Effects:** Grayscale and sepia conversion
- **Filters:** Blur, Sharpen, Emboss, and Edge Detection
- **Resize:** Resize images to custom width and height using Lanczos resampling
- **Text Overlay:** Enter custom text, adjust font size (`8` to `72`), choose a text color, and click on the image to place it
- **Reset:** Restore the image back to its original state

## Tech Stack

- **Language:** Python 3
- **GUI:** Tkinter (`tkinter`, `ttk`)
- **Image Processing:** Pillow (`PIL`)

## Installation & Usage

1. Clone the repository:

```bash
git clone [https://github.com/FurkanKarapirli/Image-Editing-Application-Using-Python.git](https://github.com/FurkanKarapirli/Image-Editing-Application-Using-Python.git)
cd Image-Editing-Application-Using-Python
```

2. Install the required dependency:

```bash
pip install pillow
```

3. Run the application:

```bash
python pythonkamp.py
```
