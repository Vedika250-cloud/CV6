# Practical 1: Grayscale Image Conversion and Analysis

## 1. Objective
To create a Python application using OpenCV to process colour images, apply different grayscale conversion methods, and perform statistical analysis of pixel intensities.

## 2. Problem Statement
Digital document management systems often require images to be converted into grayscale before performing OCR and other image-processing operations.

This practical focuses on grayscale conversion and the analysis of image brightness and contrast using statistical measurements and histograms.

## 3. Technologies and Libraries Used
- **Python:** Programming language used for implementation.
- **OpenCV (cv2):** Image reading and grayscale conversion.
- **NumPy:** Pixel-level mathematical operations and statistical calculations.
- **Matplotlib:** Image visualisation and histogram generation.
- **Pandas:** Statistical comparison tables.

## 4. Dataset
Three images are used for experimentation:
- Human portrait
- Printed document
- Outdoor photograph

The images are obtained from the designated `image-data-set` provided through Google Drive.

## 5. Methodology
The practical implements three grayscale conversion methods.

### A. OpenCV Grayscale Conversion
Uses the built-in OpenCV function:

```python
cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

### B. Manual Weighted Grayscale Conversion
Implements the standard weighted RGB formula:

**Gray = 0.299R + 0.587G + 0.114B**

Green receives the highest weight because human vision is more sensitive to green light.

### C. Equal-Weight Grayscale Conversion
Assigns equal importance to all three colour channels:

**Gray = (R + G + B) / 3**

The results are compared to understand how different channel-weighting strategies affect grayscale images.

## 6. Statistical Analysis
The following parameters are calculated for each grayscale image:

| Parameter | Description |
|---|---|
| Minimum Intensity | Lowest pixel intensity |
| Maximum Intensity | Highest pixel intensity |
| Mean Intensity | Average pixel brightness |
| Standard Deviation | Variation in pixel intensities, indicating contrast |

## 7. Histogram Analysis
Histograms are generated to visualise the distribution of grayscale pixel intensities.

- **X-axis:** Pixel intensity values (0–255).
- **Y-axis:** Number of pixels at each intensity.

## 8. Experimental Analysis
The practical investigates:

1. Differences between the three grayscale conversion methods.
2. Intensity distribution across the three images.
3. Image contrast based on standard deviation.
4. Effects of equal RGB weights compared with weighted grayscale conversion.

## 9. Expected Outputs
- Original colour images.
- Grayscale images using OpenCV.
- Grayscale images using manual weighted conversion.
- Grayscale images using equal-weight conversion.
- Pixel intensity histograms.
- Statistical comparison tables.
- Observations and conclusions.

## 10. Conclusion
This practical demonstrates different techniques for converting colour images into grayscale using OpenCV and manual mathematical operations. Statistical measurements and pixel intensity histograms help analyse image brightness and contrast. Comparing weighted and equal-weight conversions also demonstrates how the contribution of individual colour channels affects the resulting grayscale image.

## 11. Execution
The implementation is provided in the Jupyter Notebook:

`practical1_Vedika_Singh.ipynb`

The notebook contains the Python code, image-processing operations, statistical analysis, visual outputs, observations, and discussion of the results.