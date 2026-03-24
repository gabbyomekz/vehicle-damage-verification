# 🚗 Vehicle Damage Verification using Deep Learning (CNN)

## 📌 Project Overview
Manual vehicle damage inspection in the insurance and automotive industries is often slow, inconsistent, and prone to human error. Automating this process using computer vision can significantly improve efficiency, reduce fraud, and standardise assessments.

This project presents a multi-class vehicle damage classification system built using Convolutional Neural Networks (CNNs). The model is trained to identify different types of vehicle damage from images, enabling scalable and automated damage verification.

---

## 🎯 Objectives
- Develop a CNN-based model to classify vehicle damage types  
- Automate inspection and verification workflows  
- Improve consistency and speed of damage assessment  
- Demonstrate a real-world application of deep learning in computer vision  

---

## 🧠 Problem Statement
Vehicle damage assessment is critical for:
- Insurance claim processing  
- Vehicle inspections  
- Fleet maintenance  

Traditional manual inspection:
- Is time-consuming  
- Lacks consistency  
- Can lead to misclassification or fraud  

This project addresses these issues using image classification techniques to automatically identify specific types of vehicle damage.

---

## 🗂️ Dataset & Classes
The dataset contains labelled images across **6 damage categories**:

- Crack  
- Dent  
- Glass Shatter  
- Lamp Broken  
- Scratch  
- Tire Flat  

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Image resizing to **128 × 128 pixels**
- Data normalization
- Dataset can in train and test folders, while train was split into:
  - Training set with labels (80%) 
  - Validation set with labels (20%)
  - Test set with no labels 
- Data augmentation using ImageDataGenerator to improve generalisation  

---

### 🔹 Model Architecture
- Model Type: **Convolutional Neural Network (CNN)**  
- Output Layer Activation: **Softmax** (multi-class classification)  
- Optimiser: **Adam (default learning rate)**  
- Loss Function: **Categorical Crossentropy**

---

### 🔹 Training Configuration
- Image Size: `128 × 128`  
- Batch Size: `32`  
- Epochs: `30`  

---

## 📊 Model Performance

### 🔹 Overall Performance
- **Accuracy:** 67%  
- **Weighted F1-score:** 0.66  

---

### 🔹 Classification Report

| Class           | Precision | Recall | F1-Score |
|----------------|----------|--------|---------|
| Crack          | 0.00     | 0.00   | 0.00    |
| Dent           | 0.54     | 0.71   | 0.61    |
| Glass Shatter  | 0.86     | 0.90   | 0.88    |
| Lamp Broken    | 0.66     | 0.49   | 0.56    |
| Scratch        | 0.68     | 0.58   | 0.63    |
| Tire Flat      | 0.88     | 0.86   | 0.87    |

---

![Confusion Matrix](saved_plots/def_conf_matrix.png)

---
## 📈 Key Insights

### ✅ Strong Performance
- **Glass Shatter** and **Tire Flat** achieved high precision and recall  
- These classes likely have **distinct visual features**, making them easier to classify  

### ⚠️ Moderate Performance
- **Dent, Scratch, Lamp Broken**
- Likely affected by:
  - Visual similarity between classes  
  - Variability in image quality  

### ❌ Weak Performance
- **Crack (F1 = 0.00)**
- Likely due to:
  - Class imbalance (very low sample size)  
  - Subtle visual features difficult for CNN to detect  

---

## 🛠️ Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Google Colab  

---

## 📁 Project Structure
```
vehicle-damage-verification/
├── DATASET/            		# Contains Train and Test folders housing data for all classes of vehicle damage
├── models/             		# The best CNN model saved from training
├── saved_plots/			# Generated outputs like confusion matrix, accuracy and loss plots, model predictions
├── vehicle_damage_verification         # Jupyter notebook for analysis and modeling
├── created_test_data_with_labels	# Generated test data with labels for stakholders
├── README.md           		# Project overview and documentation
├── requirements.txt			# List of Python dependencies for easy setup
```

---

## ▶️ How to Run

### Clone the repository:
```bash
git clone https://github.com/your-username/vehicle-damage-verification.git
```

### Navigate into the project folder:
```bash
cd vehicle-damage-verification
```

### Launch Jupyter Notebook:
```bash
jupyter notebook
```

### Run:
```bash
vehicle_damage_verification.ipynb
```
---

## 💼 Skills Demonstrated

- Deep Learning (CNNs)
- Computer Vision
- Multi-class Classification
- Image Preprocessing
- Model Evaluation & Interpretation
- Critical Analysis of Model Performance

---

## 🧠 Limitations
- Class imbalance affects model performance
- Some damage types are visually similar (e.g., scratch vs crack)
- Model trained from scratch (no transfer learning)
- Limited dataset size impacts generalisation

---

## 🚀 Future Improvements
- Use **transfer learning** (e.g., ResNet, EfficientNet)
- Apply **class balancing techniques** (oversampling / class weights)
- Increase dataset size
- Implement **object detection (YOLO, Faster R-CNN)** for localisation
- Deploy model using **Streamlit or Flask**

---

## 📌 Conclusion

This project demonstrates how deep learning can be applied to automate vehicle damage verification. While the model achieves reasonable performance, it also highlights real-world challenges such as class imbalance and feature similarity, providing a strong foundation for further optimisation and deployment.

---

## 👨‍💻 Author

Developed by [Gabriel Omeke]

📧 Contact: [gabrielomeke92@gmail.com](mailto:gabrielomeke92@gmail.com)

🔗 GitHub: [github.com/gabbyomekz](https://github.com/gabbyomekz)
