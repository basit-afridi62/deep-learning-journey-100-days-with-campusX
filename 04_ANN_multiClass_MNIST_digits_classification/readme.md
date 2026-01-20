# 🧠 MNIST Handwritten Digits Classification using Artificial Neural Network (ANN)

This project implements a **Multilayer Perceptron (MLP)**, also known as a **basic Artificial Neural Network (ANN)**, to classify handwritten digits (0–9) from the popular **MNIST dataset**. The model is trained to recognize images of digits written by hand and predict their corresponding labels.

---

## 📂 Project Overview

The notebook trains an ANN to perform **multiclass classification** (10 classes: digits 0 through 9).  
It uses **softmax activation** in the output layer and **sparse categorical cross-entropy** as the loss function.

---

## 🧩 Key Concepts Explained

### 🔹 1. Multiclass Classification
In this problem, each image belongs to one of **10 possible classes** (digits 0–9).  
Unlike binary classification (where output is 0 or 1), here the model must assign probabilities to multiple categories.

To handle this, the ANN produces **10 output neurons**, one for each digit class.

---

### 🔹 2. Softmax Activation (in Output Layer)
The final layer of the ANN uses **softmax activation**:

\[
Softmax(z_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
\]

- It converts the raw output scores (logits) into **probabilities** that sum up to 1.
- Each neuron’s output represents the probability that the input image belongs to that digit.
- The class with the **highest probability** is selected as the prediction.

Softmax is ideal for **multiclass classification**, ensuring clear probability interpretation for each class.

---

### 🔹 3. Sparse Categorical Cross-Entropy vs Categorical Cross-Entropy

Both are used for multiclass classification — but differ in **how labels are represented**.

| Type | Label Format | When to Use |
|------|---------------|--------------|
| `categorical_crossentropy` | One-hot encoded labels (e.g., [0,0,1,0,0,0,0,0,0,0]) | Use when you manually convert labels to one-hot |
| `sparse_categorical_crossentropy` | Integer labels (e.g., 2 for digit '2') | Use when labels are integers (no one-hot encoding needed) ✅ |

👉 Since the MNIST labels are **integers (0–9)**, we use `sparse_categorical_crossentropy` to simplify training without manual one-hot encoding.

---

## ⚙️ Model Summary

The ANN typically includes:
- **Input Layer:** 784 neurons (28×28 pixels flattened)
- **Hidden Layers:** Dense layers with ReLU activation for nonlinearity
- **Output Layer:** 10 neurons (for digits 0–9) with Softmax activation

Optimizer used: **Adam**  
Loss Function: **Sparse Categorical Cross-Entropy**  
Metric: **Accuracy**

---

## 📈 Results

### 🖼️ Loss and Accuracy During Training
![](Capture1.PNG)

This plot demonstrates how the **training loss decreases** and **accuracy improves** across epochs — confirming that the ANN successfully learns from the MNIST dataset.

---

### 🖼️ Prediction Results
![](Capture2.PNG)

This figure displays sample **predictions** made by the trained ANN — visualizing how well the model recognizes digits from unseen test data.

---

## 🚀 How to Run
1. Open the Jupyter notebook:  
   `mnist_handwrittenDigits_classification.ipynb`
2. Run all cells sequentially.


---

## 🧾 Summary

This project demonstrates:
- How a **Multilayer Perceptron (ANN)** works for image classification.
- Why **softmax** is used for multiclass problems.
- Why **sparse categorical cross-entropy** simplifies training when labels are integers.
- The successful classification of **handwritten digits (0–9)** using a simple neural network.

---
