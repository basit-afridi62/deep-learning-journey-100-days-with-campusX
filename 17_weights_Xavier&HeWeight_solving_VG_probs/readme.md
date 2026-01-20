# 🎯 Weight Initialization: Xavier / Glorot & He  

📚 **Further Study:**  
- 📝 [Weight Initialization Techniques in Neural Networks — Pinecone Blog](https://www.pinecone.io/learn/weight-initialization/)  

---

## 🧠 Why Weight Initialization Matters  

In deep neural networks, the starting values of weights have a big impact on how training proceeds:  
- If weights are too small → activations shrink → gradients vanish → slow or no learning.  
- If weights are too large → activations saturate (for sigmoid/tanh) or explode → training becomes unstable or diverges.  
- Poor initialization makes training deep networks hard; good initialization helps signals and gradients flow well.  

---

## 📏 Xavier / Glorot Initialization  

- Proposed by Xavier Glorot & Yoshua Bengio, 2010. :contentReference[oaicite:5]{index=5}  
- Designed for activation functions with roughly **zero-mean** (e.g., tanh, sigmoid) so that forward activations and backward gradients maintain a reasonable scale.  
- Typical formula for uniform:  
  $$ W \sim \mathcal U\left( -\sqrt{\frac{6}{\text{fan\_in} + \text{fan\_out}}}, \; \sqrt{\frac{6}{\text{fan\_in} + \text{fan\_out}}} \right) $$  
- Works well for layers using sigmoid or tanh, or when you want balanced propagation of signal and gradient.

---

## 🔥 He Initialization  

- Proposed by Kaiming He et al., 2015. :contentReference[oaicite:7]{index=7}  
- Tailored for activation functions like ReLU (which are not zero-mean: half the inputs produce zero activation) and variants.  
- For example for normal distribution:  
  $$ W \sim \mathcal N\left(0,\; \frac{2}{\text{fan\_in}} \right) $$  
- Helps maintain variance of activations and gradients even though half the activations are zero, improving convergence for ReLU networks.

---

## ✅ When to Use Which  

- Use **Xavier/Glorot** when using activation functions like **sigmoid** or **tanh** (or others that are symmetric/zero-mean).  
- Use **He Initialization** when using **ReLU**, **Leaky ReLU**, or other non-zero-mean activations.  
- Always set the initializer appropriately in your framework (e.g., `kernel_initializer='glorot_uniform'`, `initializer_he_normal`, etc.).  
- Good initialization reduces the need to manually tune very small learning rates, helps avoid vanishing/exploding gradients, and speeds up training.

---

## 🔍 Summary Table  

| Initialization Method           | Activation Suitability             | Key Idea                              |
|----------------------------------|-----------------------------------|--------------------------------------|
| Xavier / Glorot                 | Tanh, Sigmoid, zero-mean activations | Balance variance of activations & gradients |
| He                              | ReLU and variants                  | Adjust for half of activations being zero |

---

✍️ **Author:** Abdul Basit  
