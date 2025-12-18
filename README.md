# Number Recognition using YOLOv8

This notebook implements a **number (digit) recognition system** using **YOLOv8** for object detection.
The dataset is downloaded directly from **Roboflow**, and the model is trained and evaluated using the **Ultralytics YOLO CLI** inside a **Kaggle environment**.

---

## Project Description

The goal of this project is to detect and recognize numeric digits in images by treating each digit as an object detection problem.
YOLOv8 is used for its real-time performance and high accuracy.

The notebook covers:

* Dataset download from Roboflow
* YOLOv8 training
* Model inference on test images
* Visualization of predictions

---

## Workflow Overview

1. **Dataset Download**

   * Uses the `roboflow` Python SDK
   * Downloads a YOLOv8-formatted dataset

2. **Training**

   * Trains a YOLOv8 detection model on the digit dataset
   * Uses Ultralytics YOLO CLI commands

3. **Prediction**

   * Runs inference on test images
   * Applies confidence thresholding

4. **Visualization**

   * Displays predicted images with bounding boxes

---

## Technologies Used

* **Python**
* **YOLOv8 (Ultralytics)**
* **Roboflow**
* **OpenCV**
* **NumPy**
* **Jupyter Notebook**
* **Kaggle Environment**

---

## Notebook Content

* Dataset download using Roboflow API
* YOLOv8 training command
* YOLOv8 prediction command
* Visualization of detection results

---

## 👤 Author

**Abdallah Hesham**
