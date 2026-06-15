# Computer Vision & Digital Image Processing Labs

This repository contains a structured collection of computer vision and digital image processing lab notebooks developed as part of my practical coursework. The work covers the fundamentals of image representation, intensity transformations, filtering, frequency-domain enhancement, image restoration, morphology, thresholding, edge detection, and marker-based segmentation.

The goal of this repository is to demonstrate my hands-on experience with core computer vision techniques using Python, OpenCV, NumPy, Matplotlib, SciPy, and scikit-image. Each notebook includes implementation steps, visual outputs, comparisons, and short interpretations of the results.

---

## Repository Overview

The labs are organized as a progressive learning path, starting from basic image representation and moving toward more advanced segmentation and object counting workflows.

| Notebook                      | Main Topic                                      | Key Concepts                                                                                                                            |
| ----------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `gulbaharcetin_lab1(1).ipynb` | Introduction to Digital Image Processing        | RGB/BGR image representation, memory calculation, OpenCV image loading, image visualization                                             |
| `gulbaharcetin_lab2(1).ipynb` | Sampling, Quantization, Distances, Connectivity | DPI comparison, Nyquist theorem, aliasing, 3-bit and 5-bit quantization, Euclidean/Manhattan/Chessboard distance, 4- and 8-connectivity |
| `gulbaharcetin_lab3(1).ipynb` | Intensity Transformations                       | Negative transformation, logarithmic transformation, gamma correction, PSNR calculation                                                 |
| `gulbaharcetin_lab4(1).ipynb` | Spatial Filtering                               | Mean filtering, Gaussian filtering, median filtering, salt-and-pepper noise removal, PSNR comparison, unsharp masking                   |
| `gulbaharcetin_lab5(1).ipynb` | Histogram-Based Enhancement                     | Histogram analysis, histogram equalization, CDF comparison, CLAHE, gamma correction for dark images                                     |
| `lab_6(1).ipynb`              | Frequency-Domain Enhancement                    | Fourier transform, frequency spectrum analysis, Gaussian-based frequency filtering                                                      |
| `gulbaharcetin_lab8(1).ipynb` | Image Restoration                               | Gaussian point spread function, blur degradation simulation, inverse filtering, Wiener filtering, PSNR evaluation                       |
| `lab_9(1).ipynb`              | Morphological Image Processing                  | Opening, structuring element size comparison, morphological gradient, object counting pipeline                                          |
| `lab_10(1).ipynb`             | Edge Detection                                  | Sobel gradients, gradient magnitude, Canny edge detection, morphological gradient comparison                                            |
| `lab_11(1).ipynb`             | Thresholding                                    | Otsu thresholding, manual Otsu calculation, global vs. adaptive thresholding comparison                                                 |
| `lab_12_(1).ipynb`            | Watershed Segmentation                          | Otsu thresholding, morphological opening, distance transform, connected components, marker-based watershed, object counting             |

---

## Skills Demonstrated

This repository highlights practical experience in:

* Reading, processing, and visualizing images with OpenCV and Matplotlib
* Understanding RGB/BGR image formats and image memory requirements
* Applying sampling, quantization, and connectivity concepts
* Performing point-wise intensity transformations such as negative, log, and gamma correction
* Improving image quality using histogram equalization and CLAHE
* Removing noise using mean, Gaussian, and median filters
* Evaluating image enhancement quality with PSNR
* Working with frequency-domain representations using Fourier transforms
* Simulating image degradation and applying restoration methods such as inverse and Wiener filtering
* Using morphological operations for noise removal, boundary extraction, and object counting
* Comparing edge detection methods including Sobel, Canny, and morphological gradients
* Applying global, adaptive, and Otsu thresholding
* Building a marker-based watershed segmentation pipeline for separating and counting objects

---

## Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib
* SciPy
* scikit-image
* pandas
* Google Colab / Jupyter Notebook

---

## How to Run

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name

python -m venv .venv
source .venv/bin/activate

pip install numpy matplotlib opencv-python scipy scikit-image pandas jupyter

jupyter notebook
```

For Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

The notebooks can also be opened and executed directly in Google Colab.

---

## Why This Repository Matters

These labs demonstrate my ability to implement and analyze foundational computer vision algorithms from scratch or with standard libraries. The notebooks show not only how each method is applied, but also how results are interpreted visually and quantitatively.

This repository is especially relevant for computer vision internship applications because it reflects practical experience with image preprocessing, feature and edge extraction, image enhancement and restoration, segmentation pipelines, object counting, and experimental result interpretation.

---

## Future Improvements

Possible improvements for this repository include:

* Adding a unified `requirements.txt`
* Refactoring repeated visualization code into utility functions
* Adding sample input images in a dedicated `data/` folder
* Creating a short demo notebook that summarizes the complete pipeline
* Extending the repository with deep learning-based computer vision models such as CNN classification or object detection

---

## Author

**Gulbahar Cetin**
Computer Vision & Digital Image Processing Lab Portfolio

---

## License

This repository is intended for educational and portfolio purposes.
