# Practical 4: Geometric Image Transformations Using OpenCV

## Aim

To learn about geometric transformations of digital images using Python and OpenCV.

## Objectives

- Read and display colour images.
- Rotate images at different angles.
- Apply horizontal and vertical translation.
- Resize images using different scale factors.
- Perform horizontal and vertical flipping.
- Compare Bilinear, Bicubic and Nearest Neighbour interpolation techniques.
- Analyze visual quality of the results as well as changes in dimensions of the images.

## Technologies Used

- Python – Programming language
- OpenCV (cv2) – Image processing and transformations
- NumPy – Matrix and numerical operations
- Matplotlib – Image visualization
- Pandas – Dimension comparison table
- Google Colab – Development environment

## Images Used

Three sample images were used:

1. 01_coins.png
2. 02_cat.png
3. 03_camera.png

## Transformations Performed

1. Image Rotation

Images were rotated at the following angles:

30°
45°
90°
180°

An image is rotated about a point. To keep the rotated image from being cropped, the canvas size was changed.

2. Image Translation

Images were shifted horizontally and vertically:

Horizontal: +50 pixels and +100 pixels
Vertical: +30 pixels and +60 pixels

An image is translated when its position on the canvas is changed.

3. Image Scaling

Images were resized using these scaling factors:

0.5× – Reduces image size.
1.5× – Enlarges image size.
2.0× – Doubles image size.

4. Image Flipping

The following flipping operations were performed:

Horizontal Flip
Vertical Flip
Both Horizontal and Vertical Flip

5. Interpolation Comparison

Three interpolation techniques were compared during image resizing:

- Method
- Description
- Nearest Neighbour
- Selects the nearest pixel value.
- Bilinear
- Calculates pixel values using four neighbouring pixels.
- Bicubic
- Uses sixteen neighbouring pixels to produce smoother results.

Both image enlargement and reduction were performed for comparison.

## Results and Observations

- Images may have their dimensions changed when rotated.
- When translating an image its original dimension is kept the same.
- With scaling both width and height of an image are changed.
- Flipping produces a mirror image.
- With the nearest neighbour interpolation block like effect on enlarged images can be seen.
- Bilinear interpolation is smooth compared to nearest neighbour.
- Bicubic interpolation is smoother than the above two and produces more detailed enlargement of an image.
- Resizing an image several times results in poor image quality.

## Dimension Comparison

A dimension comparison table was generated using Pandas. It contains:

- Image name
- Transformation applied
- Width in pixels
- Height in pixels
- Total number of pixels

## Conclusion

This practical allowed us to explore different geometric transformations on digital images using Python and OpenCV. Rotation, translation, scaling and flipping were some of the transformations carried out. Visual and physical effect of these transformations on the image as well as comparison of different interpolation techniques was carried out in this practical.

These are common transformations applied to images during preprocessing as part of image processing, computer vision and data augmentation techniques.

## How to Run

Open notebook in Google Colab.
Upload the three sample images.
Run the cells in the notebook.
Look at the image transformations and dimensions comparison.
Download the final results along with the ZIP file.

Author

Vedika Singh

Practical: 4 – Geometric Image Transformations