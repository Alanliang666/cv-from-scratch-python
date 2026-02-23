# 🔬 Computer Vision From Scratch — Python Image Processing

> **Building image analysis algorithms without any CV libraries — pixel by pixel.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Topics](https://img.shields.io/badge/Topics-Image%20Processing%20%7C%20Algorithms%20%7C%20CV-orange)]()

---

## 🎯 What Makes This Different

Most developers call `cv2.GaussianBlur()` or `cv2.Canny()` and move on.

This repository implements every algorithm **from scratch using only raw pixel RGB data** — no OpenCV, no scikit-image, no shortcuts. Each project forces you to understand *why* an effect works, not just *that* it works.

---

## 📂 Projects

### 🔥 1. Fire Detection System

Scans every pixel in an image and classifies it as fire or background using a dynamic color threshold.

**Algorithm:**
- Computes per-pixel average brightness: `avg = (R + G + B) / 3`
- Detects fire when: `R > avg × HURDLE_FACTOR`
- Highlights fire in pure red; converts background to grayscale for maximum contrast

**Key insight:** Threshold-based detection without any ML model — pure statistical reasoning on pixel values. The same principle underlies many real-time safety systems.

| Before | After |
|--------|-------|
| ![before](https://github.com/user-attachments/assets/18bca155-1457-49d0-ba19-a2246603d4a3) | ![after](https://github.com/user-attachments/assets/17b4877b-e662-4b2a-8680-3f8cff1a4559) |

---

### 👻 2. StanCodoshop — Ghost Object Removal

Reconstructs a clean background from multiple photos of the same scene by statistically eliminating moving objects (people, cars, etc.).

**Algorithm:**
1. Loads N images taken from the same position
2. For each pixel coordinate, collects N color samples across all photos
3. Computes the average color as a reference point
4. Selects the sample pixel with the smallest Euclidean distance to the average:

```
distance = √((R₁-R₂)² + (G₁-G₂)² + (B₁-B₂)²)
```

**Key insight:** Outlier removal via Euclidean distance in RGB space — the same mathematical foundation used in k-means clustering and nearest-neighbor search.

| Before (with pedestrians) | After (clean background) |
|---------------------------|--------------------------|
| ![before](https://github.com/user-attachments/assets/11f13eb4-26f2-48e9-ae90-17365776b6fa) | ![after](https://github.com/user-attachments/assets/c1bd3025-181d-4c92-8a54-80c299ef9b7f) |

---

### 🌫️ 3. Blur — 3×3 Neighborhood Averaging

Implements a box blur by computing the average RGB values of each pixel's surrounding 3×3 grid — the building block of almost every image smoothing technique.

**Algorithm:**
```python
for each pixel at (x, y):
    sample all valid neighbors in range (x-1 to x+1, y-1 to y+1)
    new_pixel.RGB = average(neighbors.RGB)
```

Edge pixels are handled gracefully — only valid (in-bounds) neighbors are counted, so no padding or border artifacts occur.

**Key insight:** Applying blur iteratively (10× in this project) mimics a larger kernel without rewriting the algorithm — the same idea behind pyramid-based image scaling.

| Before | After (×5 blur passes) |
|--------|--------------------------|
| ![before](https://github.com/user-attachments/assets/17d65b88-705f-4ecc-98e9-1074abcdf786) | ![after](https://github.com/user-attachments/assets/a5c3203d-7089-408f-a527-5cba3eb40190) |

---

### 🏞️ 4. Mirror Lake — Reflection Transform

Generates a vertical mirror image by remapping pixel coordinates through a simple geometric transformation.

**Algorithm:**
- For each pixel at `(x, y)`, maps it to `(x, height - 1 - y)` in the output canvas

**Key insight:** Affine coordinate transformation — the foundation of image warping, data augmentation in deep learning, and geometric correction pipelines.

| Before | After |
|--------|-------|
| ![before](https://github.com/user-attachments/assets/887410e7-6ea0-4e5f-8b0b-5a73c960763a) | ![after](https://github.com/user-attachments/assets/0741a864-f168-4905-ba9d-b8ee3b93bc9a) |

---

## 🧠 Skills Demonstrated

| Skill | Project |
|-------|---------|
| Pixel-level RGB manipulation | All |
| Euclidean distance in 3D color space | StanCodoshop |
| Dynamic threshold / statistical detection | Fire Detection |
| Convolution kernel (manual 3×3 averaging) | Blur |
| Coordinate / affine transformation | Mirror Lake |
| Edge case handling (boundary pixels) | Blur |
| Iterative algorithm application | Blur |
| Building CV tools without external libraries | All |

---

## 🚀 How to Run

**Install dependency:**
```bash
pip install simpleimage
```

**Each project:**
```bash
# Fire Detection
cd fire_detection && python fire.py

# Ghost Object Removal
cd stancodoshop && python stanCodoshop.py

# Box Blur
cd blur && python blur.py

# Mirror Lake
cd mirror_lake && python mirror_lake.py
```

> Each folder contains the required input image(s). No additional setup needed.

---

## 🗂️ Repository Structure

```
algorithmic-image-processing/
├── fire_detection/
│   ├── fire.py
│   └── images/
├── stancodoshop/
│   ├── stanCodoshop.py
│   └── images/
├── blur/
│   ├── blur.py
│   └── images/
│       └── smiley-face.png
├── mirror_lake/
│   ├── mirror_lake.py
│   └── images/
├── requirements.txt
└── README.md
```

---

## 💡 Why This Matters

> "Anyone can call `cv2.GaussianBlur()`. Not everyone can implement a blur kernel from scratch, handle edge pixels correctly, and explain the iterative convergence behavior."

These projects show:
- **Algorithmic thinking** — building tools from first principles, not importing solutions
- **Mathematical foundation** — Euclidean distance, affine transforms, kernel convolution
- **Code clarity** — readable functions with clear variable names and docstrings

---

## 👨‍💻 Author

**Alan Liang**

Passionate about understanding systems at the lowest level.
Open to entry-level / junior software engineer or data engineer roles.

[![GitHub](https://img.shields.io/badge/GitHub-Alanliang666-181717?logo=github)](https://github.com/Alanliang666)

---

## 📄 License

MIT — feel free to explore, fork, and learn.
