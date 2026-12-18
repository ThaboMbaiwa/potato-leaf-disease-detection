# 🥔 Automated Potato Leaf Disease Detection using CNNs & Transfer Learning

## 📌 Project Overview
This project is an AI-powered Computer Vision prototype designed to detect and classify diseases in potato plants. Early detection of crop diseases is critical for global food security, but manual visual inspection is time-consuming and prone to human error. 

This prototype provides a lightweight, highly accurate solution using **Deep Learning**, optimized for deployment on mobile devices for use by small-scale farmers in the field.

## 🧠 Key Features & Technical Highlights
* **Transfer Learning:** Utilizes **MobileNetV2** (pre-trained on ImageNet) as the base model. Chosen over heavier models like VGG16 because its depthwise separable convolutions make it lightweight and fast.
* **Handling Class Imbalance:** The dataset is highly imbalanced (1,000 images of each disease vs. only 152 healthy images). Implemented **Class Weights** during training to penalize the model for missing the minority class, achieving 91% recall on Healthy leaves.
* **Explainable AI (XAI):** Implemented **Grad-CAM** to generate heatmaps. This proves the model looks at actual disease lesions on leaves rather than background artifacts.

## 📊 The Dataset
Trained on the **PlantVillage Dataset** ([Kaggle link](https://www.kaggle.com/datasets/emmarex/plantdisease)). Filtered to three classes:
1. Potato Early Blight (1,000 images)
2. Potato Late Blight (1,000 images)
3. Potato Healthy (152 images)

## 📈 Results
* **Accuracy:** 96.6%
* **Weighted F1-Score:** 0.967
* **Model Size:** ~14 MB (MobileNetV2 Base)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Explainable AI (Grad-CAM)
![Grad-CAM Heatmaps](gradcam.png)

## 🛠️ Technologies Used
* Python 3
* TensorFlow / Keras
* TensorFlow Datasets (TFDS)
* Scikit-Learn
* OpenCV & Matplotlib
* Google Colab

## 👤 Author
Thabo Emmanuel Mbaiwa
