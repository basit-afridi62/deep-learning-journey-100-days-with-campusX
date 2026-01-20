# 🔢 Perceptron Logic Gates: AND, OR, XOR Comparison

This notebook demonstrates how a **single-layer Perceptron** learns simple logic gates — **AND**, **OR**, and **XOR** — using `scikit-learn`’s `Perceptron` model.  
It shows why the Perceptron succeeds for linearly separable problems (AND, OR) but fails for non-linear ones (XOR).

---

## 📘 Overview

The **Perceptron** is one of the simplest forms of artificial neural networks, consisting of:
- **Inputs** (features)
- **Weights**
- **Bias**
- **Activation Function (step)**

It works well for problems that can be separated by a straight line (linear boundary).  
However, it **cannot solve XOR**, which requires a non-linear boundary — motivating the invention of **Multi-Layer Perceptrons (MLPs)**.

---

## ⚙️ Requirements

Install dependencies before running:

```bash
pip install numpy matplotlib scikit-learn mlxtend
```

---

## 🧠 Logic Gates Used

| Gate | Truth Table | Expected Output |
|------|--------------|-----------------|
| **AND** | 0 0 → 0<br>0 1 → 0<br>1 0 → 0<br>1 1 → 1 | Linear ✅ |
| **OR**  | 0 0 → 0<br>0 1 → 1<br>1 0 → 1<br>1 1 → 1 | Linear ✅ |
| **XOR** | 0 0 → 0<br>0 1 → 1<br>1 0 → 1<br>1 1 → 0 | Non-linear ❌ |

---

## 🧩 Code Summary

The notebook includes:
1. **Data definition** – Inputs and outputs for each logic gate  
2. **Perceptron training** – Using `sklearn.linear_model.Perceptron`  
3. **Evaluation** – Prints weights, bias, predictions, and accuracy  
4. **Visualization** – Plots decision boundaries for AND, OR, XOR side-by-side  
5. **Comparison Plot** – All gates displayed together for visual comparison  

---

## 📸 Output Preview

Below is the output screenshot of the decision boundary plots for all gates:  
**(Included as `Capture.PNG` in the same folder)**

![Perceptron Logic Gates Output](Capture.PNG)

---

## 📊 Example Results

- **AND Gate** → ✅ Accuracy = 1.00  
- **OR Gate** → ✅ Accuracy = 1.00  
- **XOR Gate** → ❌ Accuracy = 0.50  

🧩 **Observation:**  
The Perceptron draws straight-line boundaries for AND and OR successfully, but **fails on XOR**, since XOR is **non-linearly separable**.

---

## 💡 Key Takeaways

- **Perceptrons** can only solve problems that are **linearly separable**.  
- **XOR** requires a **non-linear model** (e.g., a neural network with hidden layers).  
- This marks the transition point from **Perceptrons** to **Multi-Layer Perceptrons (MLPs)** and **Deep Learning**.

---

## 🚀 Next Step

Try implementing an **MLP** (using `MLPClassifier` or `Keras`) to correctly learn the XOR gate — showing how deeper models overcome linear limitations.

---

**Author:** Abdul Basit  
**Topic:** Perceptron Logic Gates — AND, OR, XOR  
**Tools:** Python · NumPy · scikit-learn · Matplotlib · mlxtend
