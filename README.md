# Digital Image Processing

Coursework for the Digital Image Processing course (13E044DOS) at the School of Electrical Engineering, University of Belgrade (academic year 2026/27).

The work is done in Python with NumPy, SciPy and scikit-image. The bilateral and guided filters are written from scratch with NumPy, with no OpenCV, and are checked against the scikit-image versions for both output and speed.

## Homework 1

### 1. Hiding an image inside an image (steganography)
The most significant bits of a private image are written into the least significant bits of a public image. The code covers four cases: grayscale in grayscale, color in color, grayscale in color, and color in grayscale. For the last case, the bits of one color pixel are spread over a 2×2 block of grayscale pixels. Each public pixel changes by at most 7 out of 255 levels, about 1% of the range on average, so the change is not visible.

### 2. Displaying high dynamic range (HDR) images
In the HDR images the largest pixel value is up to ten thousand times the median, so plain scaling gives an almost black image. Six methods are compared: linear scaling with clipping, gamma and logarithmic transforms, global histogram equalization, CLAHE on luminance, and CLAHE on each RGB channel. Gamma followed by CLAHE on luminance gave the best balance of contrast and natural color. Running CLAHE on each RGB channel separately shifts the colors.

![HDR tone mapping, Cafe image: linear scaling vs. gamma + CLAHE on luminance](images/hdr_cafe.png)

![HDR tone mapping, Colorcheckers image: linear scaling vs. gamma + CLAHE on luminance](images/hdr_colorcheckers.png)

*Left: the image only divided by its maximum. Right: final result (gamma + CLAHE on luminance).*

### 3. Bilateral filter (from scratch)
An edge-preserving smoothing filter whose weights depend on both distance and intensity difference. The code loops over the (2r+1)² offsets in the window and processes the whole image as one array at each offset. The notebook shows how σ_r, σ_s and the radius each change the result. Compared with `skimage.restoration.denoise_bilateral` at the same settings, the mean absolute difference is 0.007, and the NumPy version is only about 1.6× slower than the compiled library one.

### 4. Sharpening with noise protection
A plain unsharp mask amplifies noise along with detail. Here the detail layer is the difference between a lightly smoothed (9×9) and a heavily smoothed (31×31) image, so the finest, noisiest band is not amplified. A second version replaces the heavy blur with the bilateral filter from task 3.

### 5. Bonus: guided filter (from scratch)
An edge-preserving filter built on a local linear model, written as four box-filter passes plus per-pixel operations. With r = 6 and ε = 0.1² it gives results close to the bilateral filter (mean absolute difference 0.011). It is much faster, and the gap grows with the radius:

| Radius | Bilateral filter | Guided filter | Speed-up |
|---:|---:|---:|---:|
| 5 | 0.46 s | 0.03 s | ~17× |
| 20 | 6.1 s | 0.14 s | ~45× |
| 40 | 24.2 s | 0.26 s | ~92× |

*512×512 image. Bilateral time grows with the square of the radius, guided filter time only linearly.*

## Repository structure

- `homework-1/homework1.ipynb`: the full notebook with code and results
- `homework-1/homework1_report.pdf`: the written report (in Serbian), with all figures and the discussion of each task
- `images/`: figures used in this README
- `requirements.txt`: Python packages

## How to run

1. Clone the repository and install the packages with `pip install -r requirements.txt`.
2. The test images were provided by the course and are not included in this repository. The notebook reads them from a folder named `sekvence` one level above the notebook (`dir = '../sekvence/'`). Put your images there, or change `dir` in the first cells.
3. Reading the `.hdr` files uses imageio's FreeImage plugin. The notebook downloads the library once with `imageio.plugins.freeimage.download()`.
4. Open `homework-1/homework1.ipynb` in Jupyter and run the cells in order. The notebook was run with Python 3.14.

## Note

This is an individual coursework assignment. If you are a student currently taking this course, please do not copy this code for your own submission.

## Author

Đorđe Ristić, undergraduate student, Signals and Systems, School of Electrical Engineering, University of Belgrade.
