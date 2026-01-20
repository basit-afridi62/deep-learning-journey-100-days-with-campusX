# 🧠 Reduce Overfitting by Regularization  

📚 **Further Study:**  
- 📝 [Keras Regularizers Documentation](https://keras.io/api/regularizers/)  
- 📖 [Baeldung: Neural Network Regularization](https://www.baeldung.com/cs/neural-network-regularization)  

---

## 🎯 Overview  

**Regularization** is a powerful technique to **reduce overfitting** in deep learning models.  
It works by **penalizing large weights** during training, preventing the model from memorizing the training data.  

The two most common forms are:  

- **L1 Regularization (Lasso):**  
  Adds a penalty proportional to the **absolute value of weights** (‖w‖₁).  
  → Encourages **sparsity** — some weights become exactly zero.  

- **L2 Regularization (Ridge):**  
  Adds a penalty proportional to the **square of weights** (‖w‖₂²).  
  → Encourages **smaller weights** overall — smoother model.  

---

## 📉 Effect on Model  

In the visualization below, the same neural network is trained with different **regularization strengths (λ):**  

- **λ = 0:** No regularization → model overfits, following noise in training data.  
- **λ = 0.01:** Mild regularization → smoother fit, better generalization.  
- **λ = 0.1:** Strong regularization → model underfits, oversimplifying the pattern.  

---

## ⚙️ Implementation Example  

```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
from tensorflow.keras import regularizers

model = Sequential([
    Dense(64, activation='relu', kernel_regularizer=regularizers.l2(0.01), input_shape=(100,)),
    Dense(32, activation='relu', kernel_regularizer=regularizers.l1(0.001)),
    Dense(1)
])


# 📊 Visualization — Effect of Regularization  

In the plot above:

- **L1 Regularization (Lasso)** pushes some weights to **zero**, resulting in a **sparse model** that focuses only on the most important features.  
- **L2 Regularization (Ridge)** keeps all weights **small**, promoting **stable and smooth decision boundaries** across the model.  

Both methods help **reduce overfitting** and **improve test performance**, ensuring the model generalizes better to unseen data.  
When combined, they form **Elastic Net Regularization**, which balances **sparsity** (from L1) and **stability** (from L2).  

📈 These visual effects clearly demonstrate how **regularization** enables neural networks to generalize effectively by balancing **bias** and **variance**, leading to more reliable and robust predictions.  

---

✍️ **Author:** Abdul Basit  

