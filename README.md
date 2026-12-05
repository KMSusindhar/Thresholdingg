# THRESHOLDING
## Aim

## Developed By: SUSINDHAR K M
## Reg No.: 212223040218
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
Load the necessary packages

### Step2:
Read the Image and convert to grayscale

### Step3:
Use Global thresholding to segment the image.

### Step4:
Use Adaptive thresholding to segment the image.

### Step5:
Use Otsu's method to segment the image and display the results.

## Program

```

import cv2
import matplotlib.pyplot as plt

# Step 1: Read the image and convert to grayscale
image = cv2.imread('s.jpg')
gray_img = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Step 2: Display Original Grayscale Image
plt.imshow(gray_img, cmap='gray')
plt.title("Original Grayscale Image")
plt.axis('off')
plt.show()

# Step 3: Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_img, 127, 255, cv2.THRESH_BINARY
)

# Step 4: Adaptive Mean Thresholding
adaptive_mean = cv2.adaptiveThreshold(
    gray_img, 255, cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Step 5: Adaptive Gaussian Thresholding
adaptive_gaussian = cv2.adaptiveThreshold(
    gray_img, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Step 6: Otsu's Thresholding
_, otsu_thresholded = cv2.threshold(
    gray_img, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Step 7: Display all thresholding results
plt.figure(figsize=(12, 8))

plt.subplot(2, 3, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(adaptive_mean, cmap='gray')
plt.title("Adaptive Mean Thresholding")
plt.axis('off')

plt.subplot(2, 3, 4)
plt.imshow(adaptive_gaussian, cmap='gray')
plt.title("Adaptive Gaussian Thresholding")
plt.axis('off')

plt.subplot(2, 3, 5)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Thresholding")
plt.axis('off')

plt.tight_layout()
plt.show()


```
## Output

### Original Grayscale Image
<img width="296" height="429" alt="image" src="https://github.com/user-attachments/assets/3d5d9351-a775-4af8-8ccc-4556118eb8e9" />
<img width="255" height="455" alt="image" src="https://github.com/user-attachments/assets/7f3ac96c-8f89-4f54-9e18-adc201035c3e" />



### Global Thresholding
<img width="736" height="443" alt="image" src="https://github.com/user-attachments/assets/740c6fa5-6b9b-4056-8581-87a305c71815" />


### Otsu's Thresholding.
<img width="292" height="432" alt="image" src="https://github.com/user-attachments/assets/2fe0ad7f-49a2-435c-9ab0-1c2fa306b550" />
<img width="287" height="434" alt="image" src="https://github.com/user-attachments/assets/74b31fa2-a66e-4894-b656-6ef21b960ef2" />



### Adaptive Thresholding
<img width="300" height="439" alt="image" src="https://github.com/user-attachments/assets/ff4b2a3c-4624-4b55-91b1-88b8b0518818" />
<img width="314" height="437" alt="image" src="https://github.com/user-attachments/assets/22da3087-eba3-41c7-9859-b7f3302116e8" />
<img width="280" height="489" alt="image" src="https://github.com/user-attachments/assets/be946102-0923-42a8-a238-64cddbc7796d" />








## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
