# Image Segmentation Using Thresholding Techniques in OpenCV

## 1. Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

## 2. Learning Objectives

- To understand image segmentation using thresholding techniques.
- To perform Global Thresholding.
- To implement Adaptive Mean Thresholding.
- To implement Adaptive Gaussian Thresholding.
- To perform automatic threshold selection using Otsu's method.
- To compare the results of different thresholding techniques.

## 3. Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## 4. Algorithm and Explanation

**Name:** RATNAPALA P

**Register No:** 212225100037

### Step 1: Import Libraries

Import the required libraries such as OpenCV, NumPy, and Matplotlib.

- OpenCV is used for image processing.
- NumPy is used for numerical operations.
- Matplotlib is used to display images.

**Code:**
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

### Step 2: Load the Input Image

Read the input image using the `cv2.imread()` function.

The image is loaded into the program for further processing.

**Code:**
```python
image = cv2.imread('image.jpg')
```

### Step 3: Convert to Grayscale

Convert the original colour image into grayscale using the `cv2.cvtColor()` function.

Grayscale conversion removes colour information and represents the image using intensity values.

**Code:**
```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

### Step 4: Global Thresholding

Global Thresholding uses a fixed threshold value to separate foreground and background pixels.

Pixels greater than the threshold value are converted to white (255), while the remaining pixels are converted to black (0).

**Code:**
```python
_, global_thresh = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)
```

### Step 5: Adaptive Thresholding

Adaptive Thresholding calculates different threshold values for small regions of the image.

It is useful for images with uneven illumination.

**A. Adaptive Mean Thresholding**

The threshold value is calculated using the mean of neighbouring pixel values.

**Code:**
```python
adaptive_mean = cv2.adaptiveThreshold(
    gray, 255,
    cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,
    11, 2
)
```

**B. Adaptive Gaussian Thresholding**

The threshold value is calculated using the weighted sum of neighbouring pixels based on a Gaussian function.

**Code:**
```python
adaptive_gaussian = cv2.adaptiveThreshold(
    gray, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11, 2
)
```

### Step 6: Otsu's Thresholding

Otsu's Thresholding automatically determines the optimal threshold value by analysing the image histogram.

It separates the foreground and background by minimizing the variance within the two classes.

**Code:**
```python
otsu_value, otsu_thresh = cv2.threshold(
    gray, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)
```

### Step 7: Display and Compare the Results

Display the original grayscale image and the outputs obtained from Global, Adaptive Mean, Adaptive Gaussian, and Otsu's Thresholding.

This helps compare the segmentation results of different techniques.

**Code:**
```python
plt.figure(figsize=(12, 8))

plt.subplot(2, 3, 1)
plt.imshow(gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(global_thresh, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(adaptive_mean, cmap='gray')
plt.title("Adaptive Mean")
plt.axis('off')

plt.subplot(2, 3, 4)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title("Adaptive Gaussian")
plt.axis('off')

plt.subplot(2, 3, 5)
plt.imshow(otsu_thresh, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')

plt.tight_layout()
plt.show()
```

## 5. Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the image
image = cv2.imread('image.jpg')

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Global Thresholding
_, global_thresh = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)

# Adaptive Mean Thresholding
adaptive_mean = cv2.adaptiveThreshold(
    gray, 255,
    cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Adaptive Gaussian Thresholding
adaptive_gaussian = cv2.adaptiveThreshold(
    gray, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Otsu's Thresholding
otsu_value, otsu_thresh = cv2.threshold(
    gray, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Display Results
plt.figure(figsize=(12, 8))

plt.subplot(2, 3, 1)
plt.imshow(gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(global_thresh, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(adaptive_mean, cmap='gray')
plt.title("Adaptive Mean")
plt.axis('off')

plt.subplot(2, 3, 4)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title("Adaptive Gaussian")
plt.axis('off')

plt.subplot(2, 3, 5)
plt.imshow(otsu_thresh, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')

plt.tight_layout()
plt.show()

print("Otsu Threshold Value:", otsu_value)
```

## 6. Developed By

**Name:** RATNAPALA P

**Register No:** 212225100037

## 7. Output

### Original Grayscale Image
- The grayscale version of the input image is displayed.
- Serves as the input for thresholding operations.
<img width="672" height="457" alt="image" src="https://github.com/user-attachments/assets/47149a71-c619-4b59-89e3-c95275f79244" />

### Global Thresholding
- Original grayscale image is displayed.
- Thresholded image is displayed.
- A fixed threshold value is used for segmentation.
- Pixels are classified as foreground or background.
<img width="675" height="467" alt="image" src="https://github.com/user-attachments/assets/823c00c3-b6d3-427d-8a77-7a0a250fe06d" />

### Adaptive Thresholding
- Adaptive Mean Thresholded image is displayed.
- Adaptive Gaussian Thresholded image is displayed.
- Threshold values vary across different regions of the image.
- Suitable for images with uneven illumination.

<img width="667" height="466" alt="image" src="https://github.com/user-attachments/assets/7ae66663-3ea3-42db-b0e9-799129bc597e" />

<img width="676" height="477" alt="image" src="https://github.com/user-attachments/assets/8c8597d1-4e59-41d3-b5dc-894f58c2fb17" />

### Otsu's Thresholding
- Otsu segmented image is displayed.
- Optimal threshold value is calculated automatically.
- Produces improved segmentation for suitable bimodal histograms.

<img width="662" height="463" alt="image" src="https://github.com/user-attachments/assets/76109ea3-24c3-4689-a388-b40e8e7896d9" />

## 8. Result

Thus, image segmentation was successfully performed using **Global Thresholding, Adaptive Mean Thresholding, Adaptive Gaussian Thresholding, and Otsu's Thresholding** techniques in OpenCV.
