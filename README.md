# EXP-2-Record-Image-Acquisition-using-Web-Camera

# Geometric Transformations Using OpenCV

---

## Aim

To write a Python program using OpenCV to perform various geometric transformations on an image.

The program performs the following operations:

- Image Translation  
- Image Scaling (Resizing)  
- Image Shearing  
- Image Reflection (Flipping)  
- Image Rotation  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image in color mode.

### Step 3: Image Translation
- Create a translation matrix to shift the image  
- Move the image 50 pixels to the right and 80 pixels down  
- Apply transformation using `cv2.warpAffine()`  
- Display original and translated images  

### Step 4: Image Scaling
- Resize the image to 0.5× (downscale)  
- Resize the image to 2× (upscale)  
- Use `cv2.resize()`  
- Display original, downscaled, and upscaled images  

### Step 5: Image Shearing
- Create transformation matrices for:
  - Horizontal shearing  
  - Vertical shearing  
- Apply transformations using `cv2.warpAffine()`  
- Display original and sheared images  

### Step 6: Image Reflection
- Perform flipping using `cv2.flip()`:
  - Horizontal reflection  
  - Vertical reflection  
  - Both axes  
- Display all reflected images  

### Step 7: Image Rotation
- Create rotation matrices for:
  - 45° rotation  
  - 90° rotation  
- Use `cv2.getRotationMatrix2D()` and `cv2.warpAffine()`  
- Display original and rotated images  

---

##  Program
```

# ==============================================
# IMAGE TRANSFORMATIONS USING OPENCV
# ==============================================

# Step 1: Import Required Libraries

import cv2
import numpy as np
import matplotlib.pyplot as plt
import os


# Step 2: Read the Input Image in Color Mode

image_path = r"C:\Users\acer\OneDrive\Pictures\Camera Roll\Eagle_in_Flight.jpg"

img = cv2.imread(image_path)

if img is None:
    raise FileNotFoundError(
        "Image not found! Please check the image path."
    )

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

rows, cols = img.shape[:2]

print("Image loaded successfully!")
print("Image Shape:", img.shape)
print("Height:", rows)
print("Width:", cols)
print("Channels:", img.shape[2])


# Create output directory

os.makedirs("output", exist_ok=True)


# ==============================================
# Step 3: IMAGE TRANSLATION
# ==============================================

# Create translation matrix
M = np.float32([
    [1, 0, 50],
    [0, 1, 80]
])

# Apply translation
translated = cv2.warpAffine(img, M, (cols, rows))

translated_rgb = cv2.cvtColor(
    translated, cv2.COLOR_BGR2RGB
)

# Display original and translated images
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(translated_rgb)
plt.title("Translated Image")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite("output/Translated.jpg", translated)


# ==============================================
# Step 4: IMAGE SCALING
# ==============================================

# Downscaling to 0.5x
downscaled = cv2.resize(
    img, None, fx=0.5, fy=0.5
)

# Upscaling to 2x
upscaled = cv2.resize(
    img, None, fx=2, fy=2
)

downscaled_rgb = cv2.cvtColor(
    downscaled, cv2.COLOR_BGR2RGB
)

upscaled_rgb = cv2.cvtColor(
    upscaled, cv2.COLOR_BGR2RGB
)

# Display images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(downscaled_rgb)
plt.title("Downscaled 0.5x")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(upscaled_rgb)
plt.title("Upscaled 2x")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite("output/Downscaled.jpg", downscaled)
cv2.imwrite("output/Upscaled.jpg", upscaled)


# ==============================================
# Step 5: IMAGE SHEARING
# ==============================================

# Horizontal Shearing

M_horizontal = np.float32([
    [1, 0.5, 0],
    [0, 1, 0]
])

horizontal_shear = cv2.warpAffine(
    img,
    M_horizontal,
    (cols + int(0.5 * rows), rows)
)

horizontal_rgb = cv2.cvtColor(
    horizontal_shear, cv2.COLOR_BGR2RGB
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(horizontal_rgb)
plt.title("Horizontal Shearing")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite(
    "output/Horizontal_Shear.jpg",
    horizontal_shear
)


# Vertical Shearing

M_vertical = np.float32([
    [1, 0, 0],
    [0.5, 1, 0]
])

vertical_shear = cv2.warpAffine(
    img,
    M_vertical,
    (cols, rows + int(0.5 * cols))
)

vertical_rgb = cv2.cvtColor(
    vertical_shear, cv2.COLOR_BGR2RGB
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(vertical_rgb)
plt.title("Vertical Shearing")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite(
    "output/Vertical_Shear.jpg",
    vertical_shear
)


# ==============================================
# Step 6: IMAGE REFLECTION
# ==============================================

# Horizontal Reflection
horizontal_flip = cv2.flip(img, 1)

# Vertical Reflection
vertical_flip = cv2.flip(img, 0)

# Both Axes Reflection
both_flip = cv2.flip(img, -1)

# Convert images to RGB
horizontal_flip_rgb = cv2.cvtColor(
    horizontal_flip, cv2.COLOR_BGR2RGB
)

vertical_flip_rgb = cv2.cvtColor(
    vertical_flip, cv2.COLOR_BGR2RGB
)

both_flip_rgb = cv2.cvtColor(
    both_flip, cv2.COLOR_BGR2RGB
)

# Display all reflected images
plt.figure(figsize=(12, 8))

plt.subplot(2, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(2, 2, 2)
plt.imshow(horizontal_flip_rgb)
plt.title("Horizontal Reflection")
plt.axis("off")

plt.subplot(2, 2, 3)
plt.imshow(vertical_flip_rgb)
plt.title("Vertical Reflection")
plt.axis("off")

plt.subplot(2, 2, 4)
plt.imshow(both_flip_rgb)
plt.title("Both Axes Reflection")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite(
    "output/Horizontal_Flip.jpg",
    horizontal_flip
)

cv2.imwrite(
    "output/Vertical_Flip.jpg",
    vertical_flip
)

cv2.imwrite(
    "output/Both_Flip.jpg",
    both_flip
)


# ==============================================
# Step 7: IMAGE ROTATION
# ==============================================

# Find image center
center = (cols // 2, rows // 2)


# Rotation by 45 Degrees

M45 = cv2.getRotationMatrix2D(
    center, 45, 1.0
)

rotated_45 = cv2.warpAffine(
    img, M45, (cols, rows)
)

rotated_45_rgb = cv2.cvtColor(
    rotated_45, cv2.COLOR_BGR2RGB
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(rotated_45_rgb)
plt.title("Rotation by 45 Degrees")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite(
    "output/Rotated_45.jpg",
    rotated_45
)


# Rotation by 90 Degrees

M90 = cv2.getRotationMatrix2D(
    center, 90, 1.0
)

rotated_90 = cv2.warpAffine(
    img, M90, (cols, rows)
)

rotated_90_rgb = cv2.cvtColor(
    rotated_90, cv2.COLOR_BGR2RGB
)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(rotated_90_rgb)
plt.title("Rotation by 90 Degrees")
plt.axis("off")

plt.tight_layout()
plt.show()

cv2.imwrite(
    "output/Rotated_90.jpg",
    rotated_90
)


# ==============================================
# FINAL OUTPUT
# ==============================================

print("\nAll Image Transformations Completed Successfully!")

print("\nGenerated Output Files:")

for file in os.listdir("output"):
    print(file)

print("\nImages saved in the output folder.")

```

### Developed By:
**Name:** Sharmili V

### Register No:212225040405
---

##  Output

### Image Translation

<img width="600" height="416" alt="image" src="https://github.com/user-attachments/assets/5411af46-e3eb-43a1-9a0c-5cafb7f00b1e" />
  

### Image Scaling

<img width="1217" height="292" alt="image" src="https://github.com/user-attachments/assets/8c792bcd-e6e5-48d2-8616-81fba0fa86ef" />


### Image Shearing

<img width="598" height="383" alt="image" src="https://github.com/user-attachments/assets/869662e2-e863-4bd8-89b3-7b242265a2d8" />

<img width="460" height="367" alt="image" src="https://github.com/user-attachments/assets/40ff120c-5c67-4712-8cdc-36bdc566fb27" />


### Image Reflection

<img width="553" height="361" alt="image" src="https://github.com/user-attachments/assets/40e19b31-417d-42f6-b178-00da81e94b8b" />

<img width="1077" height="360" alt="image" src="https://github.com/user-attachments/assets/68592611-b601-401b-b7f7-539ae4d7e400" />



### Image Rotation

<img width="542" height="368" alt="image" src="https://github.com/user-attachments/assets/673fa61f-e1dc-47f9-8435-c79a7e4fd998" />

<img width="540" height="372" alt="image" src="https://github.com/user-attachments/assets/27eb28fd-51bf-4cbc-8564-984fae915b25" />

---

##  Result

Thus, various geometric transformations such as translation, scaling, shearing, reflection, and rotation are successfully performed using OpenCV. These transformations demonstrate how images can be spatially manipulated for different computer vision applications.
