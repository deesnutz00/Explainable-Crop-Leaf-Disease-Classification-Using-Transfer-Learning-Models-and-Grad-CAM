# 🌿 Plant Disease Classification using Deep Learning

## 📌 Overview
This project focuses on the automatic classification of plant leaf diseases using deep learning models. Multiple pre-trained convolutional neural networks (CNNs) are used and compared, including EfficientNetB4, ResNet50, and MobileNetV2. Additionally, Grad-CAM is applied to provide visual explanations of model predictions.

---

## 🎯 Objectives
- Classify plant leaf diseases from images
- Compare performance of multiple deep learning models
- Evaluate models using standard metrics
- Apply Grad-CAM for model explainability

---

## 📂 Dataset
- **Dataset Used**: PlantVillage Dataset  
- **Classes**: Multiple plant disease categories  
- **Data Split**:
  - Training: 80%
  - Validation: 10%
  - Testing: 10%

---

## 🧠 Models Used
The following pre-trained models (ImageNet weights) were used:

- EfficientNetB4
- ResNet50
- MobileNetV2

### 🔧 Training Strategy
- Transfer Learning (frozen base layers initially)
- Fine-tuning on later layers
- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy
- Batch Size: 32

---

## 📊 Evaluation Metrics
- Accuracy
- Confusion Matrix
- Training & Validation Loss
- Grad-CAM Visualizations

---

## 📈 Results Summary

| Model            | Accuracy | Model Size | Notes                    |
|------------------|---------|-----------|--------------------------|
| EfficientNetB4   | High    | Large     | Best performance         |
| ResNet50         | Medium  | Medium    | Balanced                 |
| MobileNetV2      | Lower   | Small     | Lightweight & fast       |

---

## 🔍 Explainability (Grad-CAM)

Grad-CAM is used to visualize which parts of the image the model focuses on during prediction.

- Highlights important regions in the leaf
- Helps verify if the model is learning meaningful features

---

## 🖼 Example Outputs
- Training vs Validation Accuracy/Loss graphs
- Confusion Matrix (Normalized)
- Grad-CAM heatmaps (Original | Heatmap | Overlay)

---

## 📁 Project Structure

```
project/
│
├── notebook.ipynb              # Main training & evaluation notebook
├── models/                     # Saved trained models
│   ├── effnet.keras
│   ├── resnet.keras
│   └── mobilenet.keras
│
├── dataset/                    # Dataset (train/val/test split)
│
├── results/                    # Output images
│   ├── confusion_matrix.png
│   ├── gradcam_examples.png
│
└── README.md
```

---

## ▶️ How to Run

1. Open the notebook:
   ```
   notebook.ipynb
   ```

2. Ensure dataset path is correct:
   ```python
   train_dir = "/content/dataset/train"
   ```

3. Run all cells:
   - Train models or load saved models
   - Evaluate performance
   - Generate Grad-CAM visualizations

---

## ⚠️ Requirements

Install dependencies:

```
pip install tensorflow matplotlib numpy opencv-python scikit-learn split-folders
```

---

## 🧠 Key Observations

- EfficientNetB4 achieved the highest accuracy
- MobileNetV2 provides a good trade-off between size and speed
- Grad-CAM shows that models sometimes focus on non-disease regions, indicating reliance on global patterns

---

## 🚀 Future Work

- Improve localization using better explainability methods
- Deploy model as a mobile/web application
- Use larger and more diverse datasets
- Apply segmentation before classification

---

## 👨‍💻 Author
- Name: Your Name
- Program: Computer Science
- Project: Plant Disease Detection using Deep Learning

---

## 📌 Notes
This project was developed as part of an academic submission, including implementation and research paper components.
