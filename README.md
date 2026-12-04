# Exp-7-Record-HOUGH-TRANSFORM
## Name  :Karthickkumar R
## Reg No:212223040087

# Aim:
```
     To detect straight lines in a given digital image using the Canny edge detector and Hough Transform technique in Python using OpenCV.
```

# Software Used
Programming Language: Python 3

Libraries: OpenCV (cv2), NumPy (numpy), Matplotlib (matplotlib)

Environment: Jupyter Notebook

# Algorithm:
* Start the program.
* Import the required libraries (cv2, numpy, and matplotlib.pyplot).   
* Read the input image (karthii.jpeg) using cv2.imread().   
* Convert the input BGR image into a grayscale image using cv2.cvtColor().   
* Apply Canny Edge Detection (cv2.Canny()) on the grayscale image to obtain a binary edge map.
* Apply Probabilistic Hough Transform (cv2.HoughLinesP()) on the edge-detected image to extract the coordinates $(x_1, y_1, x_2, y_2)$ of the detected lines.
* Draw the detected lines onto a copy of the original image using cv2.line().
* Display the original grayscale image, the Canny edge map, and the final image with detected lines using Matplotlib.Stop the program.

# Procedure:
* Open Jupyter Notebook and create a new Python 3 notebook.
* Import the necessary image processing and plotting modules (cv2, numpy, and matplotlib.pyplot).
* Load the target image (karthii.jpeg) from the working directory into a variable using cv2.imread().
* Convert the loaded colour image to grayscale so that intensity variations can be processed easily.
* Use the cv2.Canny() function with appropriate lower and upper threshold values to highlight the sharp edges in the grayscale image.
* Pass the edge map to cv2.HoughLinesP() along with parameters such as rho, theta, threshold, minLineLength, and maxLineGap to identify straight line segments.
* Iterate through the detected line coordinates and draw green/red lines over the original image using cv2.line().
* Plot and verify the intermediate grayscale image, Canny edge output, and final Hough line-detected image using plt.imshow().

# Program:
```
import cv2
import numpy as np
import matplotlib.pyplot as plt


image = cv2.imread('karthii.jpeg')


gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)


edges = cv2.Canny(gray_image, threshold1=50, threshold2=150, apertureSize=3)


lines = cv2.HoughLinesP(edges, rho=1, theta=np.pi/180, threshold=100, minLineLength=50, maxLineGap=10)


line_image = image.copy()
if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]
        cv2.line(line_image, (x1, y1), (x2, y2), (0, 255, 0), 2)


plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(gray_image, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(edges, cmap='gray')
plt.title('Canny Edge Detection')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(cv2.cvtColor(line_image, cv2.COLOR_BGR2RGB))
plt.title('Hough Transform - Line Detection')
plt.axis('off')

plt.tight_layout()
plt.show()
```
# Output:
<img width="521" height="412" alt="image" src="https://github.com/user-attachments/assets/5f2b128d-a88a-4bc3-afc5-efb18d6e24c8" />

<img width="488" height="403" alt="image" src="https://github.com/user-attachments/assets/81a61e77-f8e3-4822-929c-1d8dc975c881" />

<img width="492" height="402" alt="image" src="https://github.com/user-attachments/assets/cbd5154e-200c-443d-9363-11af7b3418f9" />

<img width="507" height="407" alt="image" src="https://github.com/user-attachments/assets/7855f786-226e-418d-9e97-f6f1a4f5a196" />




# Result:
        Thus, straight lines in the given image were successfully detected using Canny edge detection and the Hough Transform algorithm in Python.
