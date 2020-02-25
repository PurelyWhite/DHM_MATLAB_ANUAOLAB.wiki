# Welcome to the Matlab DHM wiki

For installation guide see: [readme](https://github.com/PurelyWhite/DHM_MATLAB_ANUAOLAB/blob/master/README.md)

### Example 1 - Single Bead Image:

Bead example image is available from examples folder under "hologram_example.tif"

1. Get the example image by downloading the latest source code through [releases](https://github.com/PurelyWhite/DHM_MATLAB_ANUAOLAB/releases). You can skip this if you're using your own example.
2. Open the app. Click "Select File" under "Processing" section.
3. Navigate to your chosen file location. We currently support tif or tiff only.
4. After opening the file, click "Set ROI". A new window will open with chosen image. Select region of interest for retrieval by clicking and dragging. The image and ROI will appear in the preview panel on the lower right.
5. Click either "Run Manual" or "Run Auto" to start the phase retrieval process. We suggest "Run Manual" for finer control.
5.a) "Run Manual" - A new panel will appear with the Fourier transform of the image. Three separable sections should be seen in the image. Click and drag to select the region on the right side of the image (this may be on the upper or lower quadrant depending on your image). 
5.b) "Run Auto" - "Upper Limit" and "Noise Level" can be used to control thresholding process.
6. Once complete, the program will display 6 figures showing the phase and intensity of the image. This can be saved and manipulated as desired.

## Live preview for Blackfly Camera

1. Click **Start Preview** to initiate camera.
2. Click **Live Recon**.
3. In the new window, click and drag to select **region of interest**.
4. In the new window, click and drag to select the **first order**.

## FFT Region Selection

Click and drag to select the area on the right side of the FFT, as shown in image below:

![FFT Image Selection](https://github.com/PurelyWhite/DHM_MATLAB_ANUAOLAB/blob/master/wiki/blob/fft_select.PNG)


## System Settings (IMPORTANT for quantitative volume measurements)

For quantitative volume from phase, the settings at the bottom of "Processing" must be correctly entered based off your optical setup.