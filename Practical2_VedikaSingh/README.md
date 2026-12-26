# Practical 2: RGB Channel Extraction and Visualization

## 1. Objective

Develop a Python application using OpenCV to extract, display, and reconstruct RGB channels of an image. Use the RGB channels to isolate green objects in the image. This application also isolates green objects using the HSV colour space.

## 2. Problem Statement

Image processing techniques are used by agricultural monitoring systems to identify plants from other elements in an image, such as soil and buildings.

This exercise demonstrates how colour spaces can be used to isolate objects in an image. The RGB channels are extracted and analysed to identify green objects.

## 3. Technologies and Libraries Used

- **Python:** Programming language used for implementation.
- **OpenCV (cv2):** Image reading, colour space conversion, and segmentation.
- **NumPy:** Pixel-level operations and mathematical calculations.
- **Matplotlib:** Image visualization, channel display, and histogram generation.
- **Pandas:** Statistical analysis and comparison tables.

## 4. Dataset

Three images are used for experimentation:

- Chelsea image
- Astronaut image
- Colour wheel image

Images are downloaded from the Google Drive link provided and stored in the `Images` folder.

## 5. Methodology

The practical implements RGB channel extraction, image reconstruction, and colour-based segmentation.

### A. RGB Channel Extraction

The images are initially stored in BGR format and converted into RGB format using:

```python
cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```

The Red, Green, and Blue channels are then extracted independently.

### B. RGB Channel Visualization

Each RGB channel is isolated and displayed as a grayscale image to analyse the brightness and intensity of individual pixels in each channel.

### C. Mean Intensity Calculation

The average pixel intensity of each RGB channel is calculated using NumPy to determine the contribution of each channel to the image.

### D. Image Reconstruction

The extracted Red, Green, and Blue channels are combined using:

```python
cv2.merge([R, G, B])
```

This reconstructs the original RGB image.

### E. RGB-Based Green Segmentation

A binary mask is created to identify pixels where the green intensity is greater than both red and blue intensities.

```python
mask = (G > R) & (G > B)
```

### F. HSV-Based Green Segmentation

The RGB image is converted into HSV colour space. Green regions are identified using lower and upper threshold values with OpenCV's `inRange()` function.

```python
cv2.inRange(hsv_image, lower_green, upper_green)
```

The RGB and HSV segmentation results are compared to understand the differences between both methods.

## 6. Statistical Analysis

The following parameters are calculated and compared:

| Parameter | Description |
|---|---|
| Red Mean Intensity | Average intensity of the red channel. |
| Green Mean Intensity | Average intensity of the green channel. |
| Blue Mean Intensity | Average intensity of the blue channel. |
| RGB Detected Pixels | Number of pixels identified by RGB segmentation. |
| HSV Detected Pixels | Number of pixels identified by HSV segmentation. |
| Detection Percentage | Percentage of pixels detected by each segmentation method. |

## 7. Histogram Analysis

Pixel intensity values of the RGB channels are analysed using histograms.

- **X-axis:** Pixel intensity values (0–255).
- **Y-axis:** Number of pixels at each intensity.
- **Red Histogram:** Distribution of red channel intensities.
- **Green Histogram:** Distribution of green channel intensities.
- **Blue Histogram:** Distribution of blue channel intensities.

## 8. Experimental Analysis

The practical investigates:

1. Differences in the Red, Green, and Blue channels.
2. Mean intensity variations across RGB channels.
3. Reconstruction of the original image using extracted channels.
4. Comparison between RGB-based and HSV-based green segmentation.
5. Effects of changing HSV threshold values on segmentation results.
6. Limitations of identifying vegetation using colour information alone.

## 9. Expected Outputs

- Original colour images.
- Individual Red, Green, and Blue channel images.
- RGB channel mean intensity comparison table.
- Reconstructed RGB images.
- RGB-based green segmentation masks.
- HSV-based green segmentation masks.
- RGB and HSV segmentation comparison table.
- RGB channel histograms.
- Threshold experiment results.
- Observations and conclusions.

## 10. Conclusion

This exercise demonstrates RGB channel extraction and visualization using OpenCV. Each RGB channel is isolated and analysed before reconstructing the original image. Green objects are also isolated using RGB and HSV colour spaces. Tables, histograms, and segmented images are used to compare the two colour segmentation methods and understand their results.

## 11. Execution

The implementation is provided in the Jupyter Notebook:

`practical2_Vedika_Singh.ipynb`

The notebook contains the Python code for image processing, RGB channel extraction, image reconstruction, RGB and HSV segmentation, statistical analysis, histograms, and observations of the segmented images.