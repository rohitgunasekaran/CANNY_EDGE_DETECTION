### 📚 **Author**

**Name:** Rohit G

## 🧠 Canny Edge Detection — OpenCV Workshop

### 🎯 **Aim**

To implement **Canny Edge Detection** using OpenCV in Python and visualize the process of detecting edges in an image.

---

### ⚙️ **System Requirements**

* **Programming Language:** Python 3.x
* **Libraries Used:**

  * `OpenCV (cv2)`
  * `Matplotlib`
  * `NumPy`
* **Hardware Requirements:**

  * Minimum 4GB RAM
  * Processor with 1.5GHz or higher
* **Software Requirements:**

  * Jupyter Notebook / VS Code
  * Python environment (Anaconda or pip)



### 🧩 **Algorithm / Concept**

The **Canny Edge Detection** algorithm works in the following main stages:

1. **Noise Reduction:** The image is smoothed using a Gaussian filter to reduce noise.
2. **Gradient Calculation:** The algorithm detects edge intensity and direction using the Sobel operator.
3. **Non-Maximum Suppression:** Removes unwanted pixels that are not part of the edges.
4. **Double Threshold:** Identifies strong, weak, and non-relevant edges.
5. **Edge Tracking by Hysteresis:** Final edges are determined by suppressing weak edges not connected to strong ones.



### 🧭 **Procedure**

1. Import required libraries (`cv2`, `matplotlib`, `numpy`).
2. Read the input image in grayscale mode.
3. Apply a **blurring filter** (like Gaussian or average) to remove noise.
4. Use the **`cv2.Canny()`** function to detect edges by specifying threshold values.
5. Display the original and edge-detected images using `matplotlib.pyplot`.

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np

# Read image
img = cv2.imread('gandhi.webp', 0)

# Apply blur
blur = cv2.blur(img, ksize=(1,1))

# Canny Edge Detection
edges = cv2.Canny(blur, 100, 200)

# Display
plt.figure(figsize=(10,5))
plt.subplot(1,2,1)
plt.title("Original Image")
plt.imshow(img, cmap='gray')

plt.subplot(1,2,2)
plt.title("Canny Edge Detection")
plt.imshow(edges, cmap='gray')
plt.show()
```



### 📤 **Output**

The program displays two images side by side:

* **Original Image**
<img width="727" height="419" alt="Screenshot 2025-10-30 162016" src="https://github.com/user-attachments/assets/af88cf2c-0c60-42a7-983a-d7d11dc81e8f" />



* **Edge Detected Image (Canny Output)**

  <img width="688" height="411" alt="Screenshot 2025-10-30 162027" src="https://github.com/user-attachments/assets/0f427156-63a9-4c92-9916-199abfafa9ba" />

  


### 🧾 **Result**

The Canny Edge Detection algorithm was successfully implemented.
The output shows well-defined edges of the input image, proving the effectiveness of the Canny method in extracting edge features accurately.


