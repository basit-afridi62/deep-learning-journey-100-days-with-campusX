# 🧠 Perceptron Algorithm – From Scratch & Using Scikit-Learn

## 📘 Overview
This notebook demonstrates how a **Perceptron**, one of the simplest forms of an Artificial Neural Network, learns to perform **binary classification**.  
We implement it in two ways:
1. **From Scratch (using NumPy)**
2. **Using Scikit-Learn’s built-in Perceptron model**

---

## ⚙️ What is a Perceptron?
A **Perceptron** takes several binary inputs, applies **weights and bias**, and outputs a binary result (0 or 1).  
The model updates its weights according to the **Perceptron Learning Rule**:

\[
w_i = w_i + \eta (y_{true} - y_{pred}) x_i
\]
\[
b = b + \eta (y_{true} - y_{pred})
\]

Where:
- \( \eta \): Learning rate  
- \( y_{true} \): Actual class label  
- \( y_{pred} \): Predicted class label  
- \( x_i \): Input feature  

---

## 🧩 Notebook Structure

| Section | Description |
|----------|--------------|
| **Cell 1** | Perceptron implementation **from scratch** using NumPy |
| **Cell 2** | Perceptron implementation **using Scikit-Learn** |
| **Dataset** | Logical **AND gate** — a simple binary classification problem |

---

## 🧠 AND Gate Example

| Input 1 | Input 2 | Output |
|----------|----------|--------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---

## 🚀 How to Run
Simply execute all cells in the notebook sequentially:

1. **Cell 1:** Trains the perceptron manually and prints epoch-wise weight updates.  
2. **Cell 2:** Trains a built-in `Perceptron` model from `sklearn.linear_model` for comparison.

---

## 🧩 Example Output

### 🔹 From Scratch
```
Epoch 10: weights=[0.2 0.2], bias=-0.1

Testing:
[0 0] → 0
[0 1] → 0
[1 0] → 0
[1 1] → 1
```

### 🔹 Using Scikit-Learn
```
Weights: [[0.2 0.2]]
Bias: [-0.1]
Predictions: [0 0 0 1]
```

---

## 📊 Key Concepts Covered
- Binary classification using a perceptron  
- Step activation function  
- Weight and bias update rule  
- Comparison between manual and library-based implementations  

---

## 🧰 Requirements
```
numpy
scikit-learn
```

Install using:
```bash
pip install numpy scikit-learn
```

---

## 🧠 Next Steps
- Extend to **multi-class classification** using One-vs-Rest strategy  
- Implement **XOR** classification using a Multi-Layer Perceptron (MLP)  
- Visualize the **decision boundary**  

---

## 🏁 Author
**Abdul Basit**  
Aspiring ML & AI Engineer  
📘 GitHub: [Abdul Basit](https://github.com/basit-afridi62)
