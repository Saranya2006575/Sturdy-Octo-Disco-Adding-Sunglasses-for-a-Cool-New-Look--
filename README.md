# NAME:Saranya J
# REG.NO: 212224240146

# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

## program
```python
# ---------- SUNGLASS OVERLAY ON PASSPORT PHOTO ----------

# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

print("Libraries imported successfully!")

# Load passport image
passport_img = cv2.imread('photo.jpg')

if passport_img is None:
    print("Passport image not found!")
else:
    print("Passport image loaded successfully!")
    print("Image Shape:", passport_img.shape)

# Display original passport image
plt.figure(figsize=(4,5))

plt.imshow(cv2.cvtColor(passport_img, cv2.COLOR_BGR2RGB))

plt.title("Original Passport Photo")

plt.axis("off")

plt.show()

# Load sunglass image
sunglass_img = cv2.imread('gglass.png')

if sunglass_img is None:
    print("Sunglass image not found!")
else:
    print("Sunglass image loaded successfully!")
    print("Sunglass Shape:", sunglass_img.shape)

# Display original sunglass image
plt.figure(figsize=(5,2))

plt.imshow(cv2.cvtColor(sunglass_img, cv2.COLOR_BGR2RGB))

plt.title("Original Sunglass Image")

plt.axis("off")

plt.show()

# ---------- REMOVE BLUE BACKGROUND ----------

# Convert image to HSV
hsv = cv2.cvtColor(sunglass_img, cv2.COLOR_BGR2HSV)

# Detect cyan/blue background
lower_cyan = np.array([75, 50, 50])
upper_cyan = np.array([100, 255, 255])

mask = cv2.inRange(hsv, lower_cyan, upper_cyan)

# Invert mask
mask_inv = cv2.bitwise_not(mask)

# Create alpha channel
b, g, r = cv2.split(sunglass_img)

alpha = mask_inv

# Merge into transparent RGBA image
glass_rgba = cv2.merge([b, g, r, alpha])

print("Blue background removed successfully!")

# Display transparent sunglass
plt.figure(figsize=(5,2))

plt.imshow(cv2.cvtColor(glass_rgba, cv2.COLOR_BGRA2RGBA))

plt.title("Transparent Sunglass")

plt.axis("off")

plt.show()

# ---------- GET IMAGE SIZE ----------

img_h, img_w = passport_img.shape[:2]

print(f"Width : {img_w}")
print(f"Height: {img_h}")

# ---------- PERFECT EYE REGION ----------

eye_x = 118
eye_y = 140

eye_w = 185
eye_h = 55

print(f"Eye Region -> x:{eye_x}, y:{eye_y}, w:{eye_w}, h:{eye_h}")

# Draw eye region box
debug_img = passport_img.copy()

cv2.rectangle(
    debug_img,
    (eye_x, eye_y),
    (eye_x + eye_w, eye_y + eye_h),
    (0,255,0),
    2
)

# Display eye region
plt.figure(figsize=(4,5))

plt.imshow(cv2.cvtColor(debug_img, cv2.COLOR_BGR2RGB))

plt.title("Perfect Eye Region")

plt.axis("off")

plt.show()

# ---------- RESIZE SUNGLASSES ----------

resized_glass = cv2.resize(
    glass_rgba,
    (eye_w, eye_h),
    interpolation=cv2.INTER_AREA
)

print("Sunglass resized successfully!")

# ---------- SEPARATE RGB & ALPHA ----------

glass_rgb = resized_glass[:, :, :3]

glass_alpha = resized_glass[:, :, 3] / 255.0

# ---------- CREATE OUTPUT IMAGE ----------

output_img = passport_img.copy()

# ---------- OVERLAY SUNGLASSES ----------

for c in range(3):

    output_img[
        eye_y:eye_y + eye_h,
        eye_x:eye_x + eye_w,
        c
    ] = (

        glass_alpha * glass_rgb[:, :, c]

        +

        (1 - glass_alpha) *

        output_img[
            eye_y:eye_y + eye_h,
            eye_x:eye_x + eye_w,
            c
        ]
    )

print("Perfect sunglass overlay applied!")

# ---------- DISPLAY FINAL OUTPUT ----------

plt.figure(figsize=(4,5))

plt.imshow(cv2.cvtColor(output_img, cv2.COLOR_BGR2RGB))

plt.title("Passport Photo with Perfect Sunglasses")

plt.axis("off")

plt.show()

# ---------- COMPARISON ----------

fig, axes = plt.subplots(1, 2, figsize=(8,5))

# Original image
axes[0].imshow(cv2.cvtColor(passport_img, cv2.COLOR_BGR2RGB))
axes[0].set_title("Original Passport")
axes[0].axis("off")

# Final image
axes[1].imshow(cv2.cvtColor(output_img, cv2.COLOR_BGR2RGB))
axes[1].set_title("Sunglass Overlay Result")
axes[1].axis("off")

plt.suptitle(
    "Sunglass Overlay on Passport Photo",
    fontsize=15,
    fontweight='bold'
)

plt.tight_layout()

plt.show()
```
## output:
<img width="334" height="349" alt="image" src="https://github.com/user-attachments/assets/a9b9c5c9-a28b-43f2-9ea4-a5aa9a82ba8c" />
<img width="400" height="197" alt="image" src="https://github.com/user-attachments/assets/abccc85b-7ee2-4fd2-8914-d66ceaf8ad17" />
<img width="383" height="193" alt="image" src="https://github.com/user-attachments/assets/115b42cb-a434-4673-8977-2a3edc11045d" />
<img width="330" height="357" alt="image" src="https://github.com/user-attachments/assets/c1a321ce-841b-4fd2-a0c4-8baf18d9d3b6" />
<img width="330" height="356" alt="image" src="https://github.com/user-attachments/assets/d2adc6ea-6cb9-4250-ad5c-744080e2a72a" />
<img width="837" height="463" alt="image" src="https://github.com/user-attachments/assets/e77c5e9b-44dd-493e-b381-20e7aed5321c" />



## Result:
Thus the program has been executed
