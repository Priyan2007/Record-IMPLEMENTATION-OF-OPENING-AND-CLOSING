# OPENING--AND-CLOSING
### Name - PRIYAN V
### Register Number - 212224230211
## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
Import the necessary packages

### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing Operation
 
## Program:

``` py
# Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image

image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'PRIYAN V', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create the structuring element
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')


# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')

```
## Output:

### Display the input Image
<img width="486" height="407" alt="Screenshot 2026-12-09 at 9 30 10 AM" src="https://github.com/user-attachments/assets/de54071c-7454-4c56-80fa-c0f074325529" />


### Display the result of Opening
<img width="486" height="407" alt="Screenshot 2026-12-09 at 9 30 10 AM" src="https://github.com/user-attachments/assets/af2e82fd-cbb5-4b49-bea6-c383b040215e" />


### Display the result of Closing
<img width="486" height="407" alt="Screenshot 2026-12-09 at 9 30 10 AM" src="https://github.com/user-attachments/assets/66c71a1c-5fa2-4063-862d-402ad1490d17" />




<br>
<br>

## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
