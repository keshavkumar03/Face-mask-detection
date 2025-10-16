# 🩺 Face Mask Detection using TensorFlow & OpenCV

This project aims to automatically detect whether a person is wearing a face mask or not using a **Convolutional Neural Network (CNN)** model built with **TensorFlow** and integrated with **OpenCV** for real-time video processing.

---

## 📘 Overview

During the COVID-19 pandemic, ensuring people wear masks in public spaces became a crucial safety measure. This project demonstrates a deep learning–based solution that identifies masked and unmasked faces from both static images and live webcam feeds.

---

## 📂 Dataset

The dataset used for training is the **Face Mask Detection Dataset**, publicly available on [Kaggle](https://www.kaggle.com/datasets/omkargurav/face-mask-dataset).

**Structure of the dataset:**

```

dataset/

└── data/

    ├── with_mask/

    └── without_mask/

```

* **with_mask** → Images of people wearing masks
* **without_mask** → Images of people without masks

Each class contains approximately **690 images**, providing a balanced dataset for model training.

---

## 🚀 Project Workflow

### **Step 1: Data Visualization**

The dataset is first visualized to inspect class distribution and sample image quality. This step confirms the balance between masked and unmasked images before training.

---

### **Step 2: Data Augmentation**

To enhance the dataset and improve generalization, data augmentation techniques such as rotation, flipping, and rescaling are applied. This increases the total image count and helps the model handle real-world variations.

---

### **Step 3: Data Splitting**

The dataset is divided into **training** and **testing** subsets using an 80:20 ratio.

* **Training set:** Used to train the CNN model
* **Testing set:** Used to evaluate model performance

---

### **Step 4: Model Building**

A **Convolutional Neural Network (CNN)** is constructed to classify images into two categories:

* With Mask
* Without Mask

The network includes convolutional, pooling, dropout, and dense layers, using the **Adam optimizer** and **binary cross-entropy** loss function.

---

### **Step 5: Model Training**

The model is trained using the augmented dataset for multiple epochs. Validation accuracy and loss are monitored during the process. The best-performing model is saved for later inference.

---

### **Step 6: Real-Time Mask Detection**

After training, the model is integrated with **OpenCV** to perform **real-time face mask detection** using the system’s webcam.

* Faces are detected using **Haar Cascade Classifier** or **OpenCV DNN**.
* Each detected face is passed to the CNN for classification.
* Bounding boxes are drawn around faces:

  * 🟩 Green → With Mask
  * 🟥 Red → Without Mask

Press **Esc** or **Q** to close the webcam window.

---

### **Step 7: Alternate Model (MobileNetV2 Integration)**

For better performance, a **MobileNetV2-based** pre-trained model can be used for mask prediction along with **OpenCV’s DNN face detector**. This improves detection speed and accuracy, especially on live streams.

---

## 🧾 Results

* Achieved high accuracy in distinguishing masked and unmasked faces.
* Works effectively in real-time conditions using a webcam.
* Model generalizes well for various face orientations and lighting conditions.

---

## ⚙️ Requirements

Install the following libraries before running the project:

* TensorFlow
* Keras
* OpenCV
* Matplotlib
* NumPy
* Imutils
* PIL

You can install them using:

```bash

pip install tensorflow keras opencv-python matplotlib numpy imutils pillow

```

---

## 💡 Future Improvements

* Use larger datasets with diverse demographics.
* Deploy the model on edge devices (e.g., Raspberry Pi).
* Integrate with CCTV feeds for public space monitoring.
* Implement alert or notification systems for violations.
