# 🎓 ANN Regression — Graduate Admission Prediction

This project demonstrates how an **Artificial Neural Network (ANN)** can be used to solve a **regression problem** — predicting the probability of graduate admission based on various student attributes such as GRE score, TOEFL score, university rating, and more.

---

## 🧠 Overview

Unlike classification problems (where outputs are discrete classes), this task involves predicting a **continuous value** between 0 and 1 — representing the **chance of admission**.  
Therefore, we approach it as a **regression** task using an **ANN (Artificial Neural Network)**.

### 🔸 Key Concepts
- **Model Type:** Regression (not classification)
- **Architecture:** Multilayer Perceptron (ANN)
- **Activation Function:**  
  - Hidden layers → `relu` (Rectified Linear Unit)  
    - Helps the network learn non-linear relationships efficiently.  
  - Output layer → `linear`  
    - Used for regression since we’re predicting continuous numeric values.
- **Loss Function:** `mean_squared_error (MSE)`  
  - Measures how far predicted values are from the true target values.
- **Optimizer:** `adam`  
  - Adaptive optimization algorithm for efficient gradient-based learning.

---

## 📈 Training Performance

The plot below (`Capture.PNG`) shows how the **training loss** and **validation loss** evolve over epochs.

![Loss vs Validation Loss](Capture.PNG)

- A decreasing **training loss** indicates that the model is learning patterns in the training data.
- The **validation loss** helps us monitor how well the model generalizes to unseen data.

---

## 🧪 Summary

| Component | Description |
|------------|--------------|
| **Problem Type** | Regression |
| **Model Type** | ANN / Multilayer Perceptron |
| **Output** | Continuous value (Admission probability) |
| **Loss Function** | Mean Squared Error (MSE) |
| **Output Activation** | Linear |
| **Optimizer** | Adam |
| **Performance Metric** | Loss / Validation Loss |

---

## 🧾 Results
The trained ANN successfully models the relationship between academic metrics and admission probability.  
Lower validation loss indicates that the model generalizes well and is suitable for regression-based prediction tasks.

---
