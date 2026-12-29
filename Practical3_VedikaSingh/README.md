# Practical 3: Image Negative and Binary Thresholding

## Aim

To create a Python application using OpenCV to create negative images and perform binary image segmentation using different thresholding techniques.

## Overview

Image negative and binary thresholding are basic intensity transformations in Digital Image Processing.

- Image negative reverses the intensity value of each pixel so that lighter pixels become darker and darker pixels become lighter.
- Binary thresholding creates a black and white image from a grayscale image based on a value known as the threshold value.

In this practical we will use Python with OpenCV to perform these transformation on Google Colab. We will compare different binary threshold techniques as well.

## Objectives

1. Read and display input images.
2. Convert colour images into grayscale.
3. Generate image negatives.
4. Use binary thresholding on the image using several threshold values.
5. Implement Otsu's automatic thresholding.
6. Implement adaptive thresholding.
7. Calculate the percentage of black and white pixels in the image.
8. Compare the results of the different threshold techniques on image segmentation.

## Technologies Used

- Python
- OpenCV (cv2)
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Theory

1. Image Negative Transformation

Image negative reverses the intensity of every pixel.

Formula:

S = 255 - r

Where:

- S = Output pixel intensity
- r = Original pixel intensity
- 255 = Maximum intensity value

2. Binary Thresholding

Grayscale images are converted to binary, containing only black and white pixels, using binary thresholding.

Formula:

- If intensity of the pixel > T, then value = 255 (White).
- Else intensity of the pixel <= T, then value = 0 (Black).

The threshold values used in this practical are:

- 80
- 127
- 180
- 200

3. Otsu's Thresholding

Otsu’s method looks at the histogram of a grayscale image and determines a threshold to best separate background from foreground.

4. Adaptive Thresholding

In images with nonuniform illumination and shadow, adaptive thresholding can be applied to obtain local threshold values.

Two techniques are implemented:

- Adaptive Mean Thresholding
- Adaptive Gaussian Thresholding

## Implementation

The practical processes three input images and performs the following operations:

1. Image uploading and reading.
2. Conversion into grayscale.
3. Generation of image negatives.
4. Fixed binary thresholding with 4 thresholds.
5. Automatic thresholding using Otsu's method.
6. Adaptive mean and Gaussian thresholding.
7. Calculation of percentage of black and white pixels.
8. Graphical comparison of thresholding techniques.

## Pixel Percentage Analysis

Percentage of black and white pixels in each binary image.

Black Pixel Percentage:

(Black Pixels / Total Pixels) × 100

White Pixel Percentage:

(White Pixels / Total Pixels) × 100

The resulting percentages have been comparison in the table and in bar charts.

## Observations

1. With lower threshold values, more pixels are segmented as white.
2. Higher threshold values lead to segmentation of pixels as black.
3. With a fixed threshold value, there are certain images that do not segment correctly.
4. With Otsu’s threshold method, selection of the threshold value is automatic.
5. For images with uneven lighting, adaptive thresholding provides better segmentation.
6. To help with better visualization of some of the details in an image, the image negative can be obtained by reversing the intensity values.

## Applications

- Document digitisation
- Optical Character Recognition (OCR)
- Image segmentation
- Object identification
- Industrial inspection
- Medical image processing

## Conclusion

The practical was successfully carried out using Python and OpenCV to obtain negative images and thresholds of input images.

Some threshold values were determined manually and compared with Otsu’s threshold and adaptive threshold. Resulting binary images were compared using the percentage of black and white pixels present in each.

In conclusion, selection of the threshold determines quality of image segmentation. When a global threshold value is needed, Otsu’s threshold is more suitable, whereas with unevenly illuminated images, adaptive threshold should be used.

## How to Run

1. Open the Google Colab notebook.
2. Run the library import cells.
3. Upload the three input images.
4. Execute the notebook cells sequentially.
5. Compare the original image, the negative and the thresholded images.
6. Review the table showing pixel percentages as well as the comparison graphs.
7. Download the generated output images.