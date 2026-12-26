# Practical 2: RGB Channel Extraction and Visualization

## Objective

Extract the RGB channels from the colour image, analyse the intensity distribution and then reconstruct the image. Segment out the green colour using both RGB and HSV colour space.

## Tasks Performed

1. Read and display the images (using OpenCV).
2. Change from BGR to RGB and get the R,G,B channels. Plot their histograms and find out the means.
3. Reconstruct the image and see if it is the same (pixel by pixel).
4. Segment out the green areas by doing an RGB comparison (i.e. G>R and G>B).
5. Also do this by setting some HSV thresholds.
6. See how each works on some natural veg and some artificial green stuff.
7. Look at the effects of changing the thresholds and the lighting conditions.

## Folder Structure

```
Practical2_VedikaSingh/
├── Images/
│   ├── 01_chelsea.png
│   ├── 02_astronaut.png
│   ├── 03_colorwheel.png
│   ├── Artificial_Green_Object.png
│   └── Natural_Leaf.png
├── Practical2_VedikaSingh.ipynb
└── README.md
```

## Requirements

- Python 3
- OpenCV, NumPy, Pandas, Matplotlib and Jupyter

```
pip install opencv-python numpy pandas matplotlib jupyter
```

## How to Run

Open `Practical2_VedikaSingh.ipynb` from inside this folder in VS Code or Jupyter, then choose **Run All**.

## Results on the Standard Images

| Image | RGB green pixels | HSV green pixels |
|---|---|---|
| Chelsea | 0.21% | 0.00% (6 pixels) |
| Astronaut | 0.66% | 0.13% |
| Color Wheel | 26.14% | 20.77% |

## Conclusion

The RGB comparison seemed to pick up more pixels than the HSV thresholding as HSV needs a certain range for the hue, min saturation and brightness. Colour alone does not distinguish between natural veg and other greens.

## Author

Vedika Singh
