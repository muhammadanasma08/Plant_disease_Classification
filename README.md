# 🌿 Plant Disease Classification using EfficientNet-B0

An end-to-end Deep Learning project that classifies various plant species and their respective diseases from leaf images. Built using **PyTorch**, this project leverages transfer learning to achieve high accuracy while implementing a customized data ingestion pipeline optimized for local machine constraints.

---

##  Key Features
* **State-of-the-Art Architecture:** Utilizes pre-trained **EfficientNet-B0** weights with optimized fine-tuning.
* **Custom Batch Ingestion:** Built a custom data-loop mechanism to completely bypass Windows multithreading glitches (`DataLoader` deadlocks).
* **Imbalance Handling:** Integrated class weights mathematically using `compute_class_weight` to handle heavily skewed disease categories safely.
* **Instant Inference:** Features a standalone inference function to predict individual leaf images from local files or web downloads with real-time confidence tracking.


## Performance Metrics

The model was fine-tuned for an epoch sequence and evaluated across a comprehensive test dataset containing **13,185 evaluation samples**:

* **Global Test Accuracy:** `90.00%`
* **Macro F1-Score:** `0.87`
* **Weighted Average Precision/Recall:** `0.90`

### Classification Report Snapshot
Most target classes demonstrated exceptional precision scores ranging from **95% to 100%**. Minor data variations were efficiently generalized across 38 distinct conditions.

---

## Tech Stack & Libraries Used
* **Framework:** PyTorch (Torchvision)
* **Model Baseline:** EfficientNet-B0
* **Data Handling:** NumPy, Pillow (PIL)
* **Metrics:** Scikit-Learn (Classification Report, Confusion Matrix)
* **UI Progress Tracking:** tqdm