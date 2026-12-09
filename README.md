# EDGE DETECTION

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Developed By

- **Name:** MOHAMMED JASITH J
- **Register No:**  212225230180

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('ASHFAK.png')  # Replace with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Original Image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Image')
plt.axis('off')
```

```python
sobel_x = cv2.Sobel(gray_image, cv2.CV_64F, 1, 0, ksize=5)  # Sobel in x direction
sobel_y = cv2.Sobel(gray_image, cv2.CV_64F, 0, 1, ksize=5)  # Sobel in y direction
sobel_combined = cv2.magnitude(sobel_x, sobel_y)  # Combine both directions
plt.imshow(sobel_combined, cmap='gray')
plt.title('Sobel Edge Detection')
plt.axis('off')
```

```python
laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
```

```python
canny_edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(canny_edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')
```









---

## Output

###  Original Image

<img width="294" height="410" alt="image" src="https://github.com/user-attachments/assets/f11248c5-7a1d-44a1-af2c-c37f5eb29e8d" />




###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map  


<img width="294" height="410" alt="image" src="https://github.com/user-attachments/assets/b7b57832-f44f-45a3-8bd6-4af4d9dfc7f9" />





###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  


<img width="294" height="410" alt="image" src="https://github.com/user-attachments/assets/73d5529d-8112-410e-b9cc-b7c65104c614" />




###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  


<img width="294" height="410" alt="image" src="https://github.com/user-attachments/assets/3770f6cc-10e3-48ce-a08f-1192cfa63ce6" />


---

## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
