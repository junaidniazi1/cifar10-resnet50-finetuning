Here’s a **simple GitHub README.md** for your CIFAR-10 classification project using **CNN** and **ResNet50 (Transfer Learning / Fine-tuning)** 👇

---

# 🧠 CIFAR-10 Image Classification (CNN + ResNet50 Fine-Tuning)

[https://github.com/yourusername/cifar10-resnet50-classification/video.mp4](https://github.com/yourusername/cifar10-resnet50-classification/video.mp4)

---

## 📘 Project Overview

This project classifies images from the **CIFAR-10 dataset** into 10 categories using two deep learning approaches:

1. **Baseline CNN model**
2. **Transfer Learning with ResNet50 fine-tuning**

The goal was to compare a simple CNN against a powerful pretrained ResNet50 network.

---

## 🚀 Model Performance

| Model                     | Accuracy | Loss   | Val Accuracy | Val Loss |
| ------------------------- | -------- | ------ | ------------ | -------- |
| **Simple CNN**            | 0.3883   | 1.7128 | 0.3537       | 1.7964   |
| **ResNet50 (Fine-tuned)** | 0.9660   | 0.2147 | 0.9358       | 0.2234   |

✅ **Result:** ResNet50 achieved a huge improvement in accuracy after fine-tuning.

---

## 🧩 Dataset

* **Dataset:** [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)
* **Images:** 60,000 (32x32 color images, 10 classes)

---

## ⚙️ Steps Performed

1. Loaded and preprocessed CIFAR-10 dataset
2. Built a **baseline CNN** model
3. Trained and evaluated CNN
4. Applied **Transfer Learning using ResNet50**
5. Fine-tuned final layers for better accuracy
6. Compared both models’ performance

---

## 💾 Model Saving

```python
# Save in Keras format
model.save("cifar10_resnet50.keras")

# Save in HDF5 format
model.save("cifar10_resnet50.h5")

# Export TensorFlow SavedModel (for deployment)
model.export("cifar10_resnet50_model")
```

---

## 🧪 Testing on New Data

You can test on new images or a `.7z` test file:

```python
from py7zr import SevenZipFile
import tensorflow as tf
import cv2, os, numpy as np

# Extract test.7z
with SevenZipFile("/content/test.7z", 'r') as archive:
    archive.extractall(path="/content/test")

# Load model
model = tf.keras.models.load_model("cifar10_resnet50.keras")

# Predict
img_size = (224, 224)
# (Load and preprocess images, then model.predict)
```

---

## 🏁 Results Summary

* The **CNN model** performed poorly due to limited depth and parameters.
* The **ResNet50 model**, pre-trained on ImageNet and fine-tuned on CIFAR-10, achieved **93.5% validation accuracy**, proving the power of transfer learning.

---

## 🧰 Tools Used

* TensorFlow / Keras
* OpenCV
* NumPy, Pandas
* Google Colab

---

