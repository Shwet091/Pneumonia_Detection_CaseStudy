# Pneumonia Detection Using Chest X-Ray Images

## 📖 Project Overview

This project is a case study on 
Pneumonia Detection from Chest X-Ray Images using Deep Learning Models.
We implemented and compared multiple models:

* Basic CNN
* VGG16 (Transfer Learning)
* ResNet50 (Transfer Learning)

The goal is to automatically classify chest X-ray images into:

* NORMAL
* opacity (Pneumonia)

---

## ⚙️ Project Structure

```
case_study/
│
├── chest_xray/
│   ├── train/
│   ├── val/
│   └── test/
│
├── basic_cnn_model.h5  
├── resnet50_final.h5  
├── vgg16_final.keras  
├── case_study.ipynb  
├── README.md  
└── .gitignore  
```

---

## 🚀 How to Run

1. Clone the repo:

   ```bash
   git clone https://github.com/your_username/Pneumonia_Detection_CaseStudy.git
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `case_study.ipynb` in Jupyter Notebook or VS Code and run the cells.

---

## 🧡 Requirements

* Python : 3.12.7
* TensorFlow / Keras: 2.19.0
* Matplotlib
* Scikit-learn
* Seaborn
* Numpy

---

## ✅ Key Features

* Data Augmentation
* Binary Classification with CNN, VGG16, ResNet50
* Visualization of model predictions on test data (with confidence)
* Performance Evaluation:

  * Accuracy
  * Confusion Matrix
  * ROC Curve
  * Classification Report

---

## ⚠️ Notes

* Dataset is not included due to size limits.
* You can download the dataset from [Kaggle Pneumonia Dataset](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia)

---

## 📧 Contact

For any queries, feel free to reach out.

---
